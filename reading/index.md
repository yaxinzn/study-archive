---
layout: reading
title: Paper Recall
permalink: /reading/
hero_title: Paper Recall
hero_subtitle: Literature practice
hero_desc: Recall the research question, explain the design and check the evidence against your notes.
---

<!-- paper-recall:1 -->

<script>
(function () {
  // The shared layout can put its navigation above or below this page.
  function cleanPath(path) {
    return path.replace(/\/index\.html$/i, '').replace(/\/+$/, '');
  }
  const currentRoot = cleanPath(location.pathname).replace(/\/reading$/i, '');
  const roots = new Set([currentRoot, '/study-archive', '']);

  function removeArchiveLinks() {
    for (const link of document.querySelectorAll('a[href]')) {
      if (link.closest('#readingPage')) continue;
      const name = (link.textContent.trim() || link.getAttribute('aria-label') || '')
        .replace(/\s+/g, ' ').trim().toLowerCase();
      if (name !== 'study cycles' && name !== 'updates') continue;
      if (link.origin !== location.origin && link.origin !== 'https://yaxinzn.github.io') continue;
      const path = cleanPath(link.pathname);
      const matches = name === 'study cycles' ? roots.has(path)
        : path.endsWith('/updates') && roots.has(path.slice(0, -8));
      if (!matches) continue;

      let box = link.parentElement;
      link.remove();
      // Remove only empty wrappers. Preserve other links, headings and controls.
      while (box && box.matches('li, ul, ol, nav, [role="navigation"], span, div, p')
          && !box.children.length && /^[\s·|•/–—-]*$/.test(box.textContent)) {
        const parent = box.parentElement;
        box.remove();
        box = parent;
      }
    }
  }
  removeArchiveLinks();
  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', removeArchiveLinks, { once: true });
  }
  window.addEventListener('load', removeArchiveLinks, { once: true });
})();
</script>

<style>
:root{
  --reading-green:#0f3d2e;
  --reading-green-dark:#0a2d22;
  --reading-green-soft:rgba(15,61,46,.06);
  --reading-green-softer:rgba(15,61,46,.035);
  --reading-border:rgba(0,0,0,.10);
  --reading-border-strong:rgba(0,0,0,.16);
  --reading-text:#111827;
  --reading-muted:rgba(17,24,39,.64);
  --reading-bg:#fff;
  --reading-panel:#fbfcfb;
  --reading-shadow:0 14px 34px rgba(0,0,0,.08);
  --reading-radius:14px;
}

html{
  scroll-behavior:smooth;
}
body{
  background:
    radial-gradient(circle at 18% 0%, rgba(15,61,46,.055), transparent 34%),
    linear-gradient(180deg, #fbfcfb 0%, #fff 260px);
}
.reading-page{
  max-width:1180px;
  margin:0 auto;
}
.reading-page *{
  box-sizing:border-box;
}

.reading-library-view[hidden],
.reading-study-view[hidden],
.reading-active-filters[hidden],
.reading-game-answer[hidden],
.reading-game-result[hidden],
.reading-game-control[hidden]{
  display:none !important;
}

.reading-hero,
.reading-panel,
.reading-picker,
.reading-side,
.reading-entry,
.reading-study-hero,
.reading-game-setup,
.reading-game-panel,
.reading-game-card,
.reading-game-result{
  border:1px solid var(--reading-border);
  border-radius:var(--reading-radius);
  background:var(--reading-bg);
}

.reading-primary-btn,
.reading-secondary-btn,
.reading-soft-btn,
.reading-random-row button,
.reading-filter-chip,
.reading-letter-btn,
.reading-game-control,
.reading-game-option{
  border:1px solid var(--reading-border-strong);
  border-radius:10px;
  background:#fff;
  color:var(--reading-text);
  cursor:pointer;
  font-weight:760;
  text-decoration:none;
}

.reading-primary-btn,
.reading-secondary-btn,
.reading-soft-btn{
  display:inline-flex;
  align-items:center;
  justify-content:center;
  min-height:40px;
  padding:9px 12px;
  white-space:nowrap;
}
.reading-primary-btn{
  border-color:var(--reading-green);
  background:var(--reading-green);
  color:#fff !important;
}
.reading-soft-btn{
  border-color:transparent;
  background:var(--reading-green-soft);
  color:var(--reading-green);
}
.reading-primary-btn:hover,
.reading-secondary-btn:hover,
.reading-soft-btn:hover,
.reading-random-row button:hover:not(:disabled),
.reading-filter-chip:hover,
.reading-letter-btn:hover:not(:disabled),
.reading-game-control:hover:not(:disabled),
.reading-game-option:hover:not(:disabled){
  transform:translateY(-1px);
}

/* Dashboard stats and utility toolbar */
.reading-stats{
  display:grid;
  grid-template-columns:repeat(3, minmax(0,1fr));
  gap:10px;
  margin:0 0 16px 0;
}
.reading-stat-card{
  border:1px solid var(--reading-border);
  border-radius:13px;
  background:rgba(255,255,255,.86);
  padding:12px 13px;
  box-shadow:0 8px 22px rgba(0,0,0,.035);
}
.reading-stat-label{
  color:var(--reading-muted);
  font-size:11px;
  font-weight:850;
  letter-spacing:.055em;
  text-transform:uppercase;
}
.reading-stat-value{
  margin-top:4px;
  color:var(--reading-text);
  font-size:20px;
  font-weight:920;
  line-height:1.1;
}
.reading-stat-sub{
  margin-top:3px;
  color:var(--reading-muted);
  font-size:12px;
  line-height:1.3;
}
.reading-library-toolbar{
  position:sticky;
  top:0;
  z-index:20;
  display:flex;
  gap:10px;
  align-items:center;
  justify-content:space-between;
  margin:0 0 14px 0;
  padding:10px;
  border:1px solid var(--reading-border);
  border-radius:14px;
  background:rgba(255,255,255,.92);
  backdrop-filter:blur(12px);
  box-shadow:0 10px 30px rgba(0,0,0,.055);
}
.reading-toolbar-left,
.reading-toolbar-right{
  display:flex;
  align-items:center;
  gap:8px;
  min-width:0;
  flex-wrap:wrap;
}
.reading-toolbar-label{
  color:var(--reading-muted);
  font-size:12px;
  font-weight:850;
}
.reading-sort-select{
  min-height:36px;
  max-width:210px;
  padding:7px 34px 7px 10px;
  border:1px solid rgba(0,0,0,.16);
  border-radius:10px;
  background:#fff;
  color:var(--reading-text);
  font-weight:720;
}
.reading-toolbar-btn{
  min-height:36px;
  padding:7px 10px;
  border:1px solid var(--reading-border-strong);
  border-radius:10px;
  background:#fff;
  color:var(--reading-text);
  cursor:pointer;
  font-size:13px;
  font-weight:780;
}
.reading-toolbar-btn:hover{
  transform:translateY(-1px);
}
.reading-toolbar-btn.is-active{
  border-color:var(--reading-green);
  background:var(--reading-green-soft);
  color:var(--reading-green);
}
.reading-page.is-compact .reading-entry{
  margin:8px 0;
  padding:10px 12px;
}
.reading-page.is-compact .reading-title{
  font-size:14px;
}
.reading-page.is-compact .reading-author,
.reading-page.is-compact .reading-file{
  margin-top:5px;
  font-size:13px;
}
.reading-page.is-compact .reading-note{
  margin-top:6px;
}

/* Hero */
.reading-hero{
  display:flex;
  gap:18px;
  justify-content:space-between;
  align-items:center;
  margin:18px 0 14px 0;
  padding:20px 22px;
  border-left:5px solid var(--reading-green);
  background:
    linear-gradient(135deg, rgba(15,61,46,.065), rgba(255,255,255,.96) 42%),
    #fff;
  box-shadow:0 14px 34px rgba(0,0,0,.055);
}
.reading-hero-title{
  margin:0;
  color:var(--reading-text);
  font-size:24px;
  font-weight:950;
  line-height:1.18;
  letter-spacing:-.015em;
}
.reading-hero-copy{
  margin:6px 0 0 0;
  max-width:760px;
  color:var(--reading-muted);
  line-height:1.55;
}
.reading-hero-actions{
  display:flex;
  flex:0 0 auto;
  gap:8px;
  flex-wrap:wrap;
  justify-content:flex-end;
}

/* Filters */
.reading-panel{
  margin:0 0 18px 0;
  padding:16px;
  background:rgba(255,255,255,.94);
  box-shadow:0 10px 28px rgba(0,0,0,.04);
}
.reading-panel-head{
  display:flex;
  gap:14px;
  justify-content:space-between;
  align-items:flex-start;
  margin-bottom:14px;
}
.reading-panel-title{
  margin:0;
  color:var(--reading-green);
  font-size:18px;
  font-weight:900;
  line-height:1.25;
}
.reading-panel-note{
  margin:4px 0 0 0;
  max-width:780px;
  color:var(--reading-muted);
  font-size:13px;
  line-height:1.45;
}
.reading-filter-stack{
  display:grid;
  gap:10px;
}
.reading-filter-row-main{
  display:grid;
  grid-template-columns:minmax(0,1fr);
  gap:10px;
}
.reading-filter-row-small{
  display:grid;
  grid-template-columns:minmax(145px,.9fr) minmax(170px,1fr) minmax(120px,.7fr);
  gap:10px;
  max-width:640px;
  align-items:end;
}
.reading-field{
  display:block;
  min-width:0;
}
.reading-field span,
.reading-field-label,
.reading-game-label{
  display:block;
  margin:0 0 5px 0;
  color:rgba(17,24,39,.78);
  font-size:12px;
  font-weight:850;
  letter-spacing:.01em;
}
.reading-field input,
.reading-journal-summary,
.reading-game-select{
  width:100%;
  min-height:40px;
  box-sizing:border-box;
  padding:9px 11px;
  border:1px solid rgba(0,0,0,.18);
  border-radius:10px;
  background:#fff;
  color:var(--reading-text);
  font-size:14px;
}
.reading-field input::placeholder{
  color:rgba(17,24,39,.46);
}
#readingInitialInput{
  text-transform:uppercase;
}
.reading-field input:focus,
.reading-journal-select:focus-within .reading-journal-summary,
.reading-game-select:focus{
  outline:2px solid rgba(15,61,46,.15);
  border-color:rgba(15,61,46,.48);
}

/* Compact journal dropdown */
.reading-journal-select{
  position:relative;
  max-width:100%;
}
.reading-journal-summary{
  list-style:none;
  cursor:pointer;
  display:grid;
  grid-template-columns:minmax(0,1fr) auto;
  align-items:center;
  gap:8px;
  white-space:nowrap;
}
.reading-journal-summary::-webkit-details-marker{
  display:none;
}
.reading-journal-summary::after{
  content:'▾';
  color:var(--reading-muted);
  font-size:11px;
}
.reading-journal-select[open] .reading-journal-summary::after{
  content:'▴';
}
#readingJournalSummaryText{
  overflow:hidden;
  text-overflow:ellipsis;
}
.reading-journal-menu{
  position:absolute;
  z-index:30;
  right:0;
  margin-top:7px;
  width:max-content;
  min-width:220px;
  max-width:min(320px, calc(100vw - 40px));
  max-height:280px;
  overflow:auto;
  padding:8px;
  border:1px solid var(--reading-border);
  border-radius:12px;
  background:#fff;
  box-shadow:var(--reading-shadow);
}
.reading-journal-option{
  display:flex;
  align-items:center;
  gap:8px;
  min-width:0;
  padding:7px 8px;
  border-radius:8px;
  color:var(--reading-text);
  font-size:13px;
  line-height:1.25;
  white-space:nowrap;
}
.reading-journal-option:hover{
  background:var(--reading-green-soft);
}
.reading-journal-option input{
  width:auto;
  min-height:0;
  margin:0;
}
.reading-journal-option span{
  overflow:hidden;
  text-overflow:ellipsis;
}
.reading-journal-option.is-muted{
  opacity:.42;
}

/* Initial picker and active filters */
.reading-advanced{
  margin-top:10px;
}
.reading-advanced summary{
  width:max-content;
  cursor:pointer;
  color:var(--reading-green);
  font-size:13px;
  font-weight:820;
}
.reading-letter-grid{
  display:grid;
  grid-template-columns:repeat(13, minmax(0,1fr));
  gap:5px;
  max-width:620px;
  margin-top:8px;
}
.reading-letter-btn{
  min-height:30px;
  padding:4px 0;
  font-size:12px;
}
.reading-letter-btn.is-active{
  border-color:var(--reading-green);
  background:var(--reading-green);
  color:#fff;
}
.reading-letter-btn:disabled{
  cursor:not-allowed;
  opacity:.28;
}
.reading-active-filters{
  display:flex;
  flex-wrap:wrap;
  gap:6px;
  margin-top:10px;
}
.reading-filter-chip{
  display:inline-flex;
  align-items:center;
  gap:6px;
  max-width:100%;
  padding:6px 9px;
  background:var(--reading-green-soft);
  color:var(--reading-green);
  font-size:12px;
  line-height:1.2;
}
.reading-filter-chip strong{
  color:var(--reading-green);
  font-size:13px;
}
.reading-count{
  margin-top:9px;
  color:var(--reading-muted);
  font-size:13px;
}
.reading-empty{
  display:none;
  margin-top:10px;
  padding:10px 12px;
  border:1px dashed rgba(0,0,0,.18);
  border-radius:10px;
  background:rgba(0,0,0,.025);
  color:var(--reading-muted);
}

/* Main content + side directory */
.reading-content-grid{
  display:grid;
  grid-template-columns:minmax(0,1fr) 320px;
  gap:22px;
  align-items:start;
}
.reading-main{
  min-width:0;
}

/* Review picker */
.reading-picker{
  margin:0 0 18px 0;
  padding:0;
}
.reading-picker summary{
  cursor:pointer;
  display:flex;
  gap:10px;
  justify-content:space-between;
  align-items:center;
  padding:13px 15px;
  color:var(--reading-text);
  font-weight:850;
}
.reading-picker-subtitle{
  color:var(--reading-muted);
  font-size:12px;
  font-weight:500;
}
.reading-picker-body{
  padding:0 15px 14px 15px;
  border-top:1px solid rgba(0,0,0,.08);
}
.reading-random-row{
  display:flex;
  flex-wrap:wrap;
  gap:8px;
  margin-top:12px;
}
.reading-random-row button{
  min-height:36px;
  padding:8px 10px;
  font-size:13px;
}
.reading-random-row button:disabled{
  cursor:not-allowed;
  opacity:.42;
  transform:none;
}
.reading-random-status{
  margin-top:9px;
  color:var(--reading-muted);
  font-size:13px;
}
#readingRandomList{
  margin:10px 0 0 20px;
}
#readingRandomList li{
  margin:5px 0;
}

/* Library cards */
.reading-section-title{
  margin:20px 0 10px 0;
  color:var(--reading-green);
  font-size:26px;
  line-height:1.2;
}
.reading-entry{
  margin:12px 0;
  padding:15px 17px;
  border-left:4px solid var(--reading-green);
  box-shadow:0 10px 24px rgba(0,0,0,.035);
  transition:transform .12s ease, box-shadow .12s ease, border-color .12s ease;
}
.reading-entry:hover{
  transform:translateY(-1px);
  box-shadow:0 14px 32px rgba(0,0,0,.065);
  border-left-color:var(--reading-green-dark);
}
.reading-entry[hidden]{
  display:none !important;
}
.reading-entry-top{
  display:flex;
  gap:12px;
  align-items:flex-start;
  justify-content:space-between;
}
.reading-title{
  color:var(--reading-text);
  font-weight:900;
  line-height:1.35;
  font-size:15.5px;
  letter-spacing:-.01em;
}
.reading-card-meta{
  display:flex;
  flex:0 0 auto;
  flex-wrap:wrap;
  justify-content:flex-end;
  gap:5px;
}
.reading-pill{
  display:inline-flex;
  align-items:center;
  padding:3px 7px;
  border:1px solid rgba(0,0,0,.12);
  border-radius:999px;
  background:rgba(0,0,0,.02);
  color:rgba(17,24,39,.70);
  font-size:11px;
  line-height:1.25;
}
.reading-author,
.reading-file{
  margin:8px 0 0 0;
  font-size:14px;
  line-height:1.45;
}
.reading-file a{
  display:inline-flex;
  align-items:center;
  max-width:100%;
  padding:2px 7px;
  border-radius:8px;
  background:rgba(37,99,235,.06);
  overflow-wrap:anywhere;
  text-decoration:none;
  font-weight:720;
}
.reading-file a:hover{
  background:rgba(37,99,235,.11);
  text-decoration:underline;
}
.reading-note{
  margin-top:9px;
}
.reading-note summary{
  width:max-content;
  cursor:pointer;
  color:var(--reading-green);
  font-size:13px;
  font-weight:820;
}
.reading-desc{
  margin:8px 0 0 0;
  color:rgba(17,24,39,.82);
  line-height:1.64;
}

/* Right-side focused PDF directory */
.reading-side{
  position:sticky;
  top:18px;
  max-height:calc(100vh - 36px);
  overflow:auto;
  padding:16px;
  background:rgba(255,255,255,.94);
  box-shadow:0 10px 28px rgba(0,0,0,.04);
}
.reading-side-title{
  margin-bottom:5px;
  color:var(--reading-text);
  font-weight:850;
}
.reading-side-hint{
  margin:0 0 12px 0;
  color:var(--reading-muted);
  font-size:13px;
  line-height:1.45;
}
.reading-guide-count{
  padding:10px 0;
  border-top:1px solid rgba(0,0,0,.08);
  border-bottom:1px solid rgba(0,0,0,.08);
  color:var(--reading-text);
  font-size:13px;
  font-weight:850;
}
.reading-guide-list{
  margin:10px 0 0 0;
  padding:0;
  list-style:none;
}
.reading-guide-list li{
  padding:9px 0;
  border-bottom:1px solid rgba(0,0,0,.07);
}
.reading-guide-list li:last-child{
  border-bottom:0;
}
.reading-guide-list a{
  display:block;
  font-weight:760;
  line-height:1.35;
  overflow-wrap:anywhere;
}
.reading-guide-meta{
  display:block;
  margin-top:4px;
  color:var(--reading-muted);
  font-size:12px;
  line-height:1.35;
  overflow-wrap:anywhere;
}
.reading-guide-empty{
  padding:10px 12px !important;
  border:1px dashed rgba(0,0,0,.18) !important;
  border-radius:10px;
  background:rgba(0,0,0,.025);
  color:var(--reading-muted);
  font-size:13px;
  line-height:1.4;
}

@media (max-width:980px){
  .reading-content-grid{
    grid-template-columns:1fr;
  }
  .reading-stats{
    grid-template-columns:repeat(2, minmax(0,1fr));
  }
  .reading-library-toolbar{
    position:static;
  }
  .reading-side{
    position:static;
    max-height:none;
  }
  .reading-game-setup-grid{
    grid-template-columns:1fr 1fr;
  }
}
@media (max-width:720px){
  .reading-stats{
    grid-template-columns:1fr;
  }
  .reading-library-toolbar,
  .reading-toolbar-left,
  .reading-toolbar-right{
    display:block;
  }
  .reading-toolbar-right{
    margin-top:8px;
  }
  .reading-toolbar-btn,
  .reading-sort-select{
    width:100%;
    margin-top:6px;
  }
  .reading-hero,
  .reading-panel-head,
  .reading-entry-top,
  .reading-picker summary,
  .reading-study-hero,
  .reading-game-status-row{
    display:block;
  }
  .reading-hero-actions{
    justify-content:flex-start;
    margin-top:10px;
  }
  .reading-secondary-btn{
    margin-top:10px;
  }
  .reading-filter-row-small,
  .reading-game-setup-grid,
  .reading-game-options{
    grid-template-columns:1fr;
    max-width:none;
  }
  .reading-card-meta{
    justify-content:flex-start;
    margin-top:8px;
  }
  .reading-letter-grid{
    grid-template-columns:repeat(7, minmax(0,1fr));
  }
  .reading-journal-menu{
    position:static;
    width:100%;
    min-width:0;
    max-width:none;
    box-shadow:none;
  }
  .reading-game-score{
    margin-top:8px;
    text-align:left;
  }
  .reading-game-question{
    font-size:18px;
  }
  .reading-game-answer-row{
    grid-template-columns:1fr;
    gap:2px;
  }
}

/* Paper Recall */
#readingStudyView{
  --ink:#123f35; --text:#1e302d; --sub:#536861; --line:#d9e3dd;
  --light:#f0f6ef; --paper:#fff; --bad:#963d24;
  --serif:Georgia, "Times New Roman", serif;
  max-width:986px; margin:0 auto; padding:14px 2px 34px; color:var(--text);
  font:15px/1.5 -apple-system,BlinkMacSystemFont,"Segoe UI",Arial,sans-serif;
  overflow-wrap:anywhere; text-align:left;
}
#readingPage [hidden]{display:none!important}
#readingStudyView :is(h1,h2,h3,p,ol){margin:0;padding:0;border:0;letter-spacing:normal;text-transform:none;line-height:1.45}
#readingStudyView :is(h1,h2){font:normal 26px/1.19 var(--serif);color:var(--ink);letter-spacing:-.02em}
#readingStudyView h1{font-size:clamp(31px,4.3vw,45px);letter-spacing:-.036em}
#readingStudyView h3{font-size:14px;font-weight:650;margin:22px 0 8px}
#readingStudyView :is(a,button,input,textarea){font:inherit;letter-spacing:normal;text-transform:none;box-shadow:none}
#readingStudyView :is(a,button.pr-link){color:var(--ink);text-decoration:underline;text-underline-offset:4px;text-decoration-thickness:1px;font-size:14px;font-weight:600}
#readingStudyView :is(button,input,textarea){appearance:none;margin:0;border:1px solid var(--line);border-radius:9px;background:var(--paper);color:var(--text);padding:10px 14px;height:auto;min-width:0;max-width:100%}
#readingStudyView button{cursor:pointer;font-weight:600;font-size:14px;line-height:1.4;white-space:normal;transition:background .15s}
#readingStudyView button:disabled{cursor:default}
#readingStudyView :is(a,button,input,textarea):focus-visible,#prModes label:has(input:focus-visible){outline:3px solid #d68f35;outline-offset:3px}
#readingStudyView [tabindex="-1"]:focus{outline:none}
#readingStudyView button:hover:not(:disabled),#readingStudyView button[aria-pressed="true"]{background:var(--light);color:var(--ink);border-color:#6b9280}
#readingStudyView button.pr-primary{background:var(--ink);border-color:var(--ink);color:white;padding:12px 20px}
#readingStudyView button.pr-primary:hover:not(:disabled){background:#245c4c;color:#fff}
#readingStudyView button.pr-primary:disabled{background:#e6ede9;color:#52645e;border-color:#e6ede9}
#readingStudyView .pr-small{font-size:13px;color:var(--sub);line-height:1.5}
.pr-top,.pr-between,.pr-intro,.pr-brand,.pr-actions{display:flex;align-items:center;justify-content:space-between;gap:12px}
.pr-top{padding:0 0 15px}
.pr-brand{font:600 25px/1.2 var(--serif);color:var(--ink);letter-spacing:-.04em;gap:10px}
#readingStudyView .pr-link{border:1px solid var(--line);border-radius:9px;background:white;padding:8px 13px;text-decoration:none}
#readingStudyView .pr-link:hover{border-color:var(--ink);text-decoration:underline}
.pr-intro{padding:15px 32px;min-height:153px;background:#eaf2e8;border:1px solid #dae6d8;border-radius:17px;color:var(--ink);margin-bottom:20px}
#readingStudyView .pr-intro p{max-width:490px;margin-top:9px;font-size:16px;color:#395a4e}
.pr-art{width:26%;flex-shrink:0;max-width:248px}
.pr-grid{display:grid;grid-template-columns:minmax(0,1.48fr) minmax(315px,1fr);gap:20px;align-items:start}
.pr-box{padding:24px;border-radius:16px;background:var(--paper);border:1px solid var(--line);box-shadow:0 4px 14px #14352605;min-width:0}
#prModes{display:grid;gap:5px;margin-top:14px}
#prModes label{display:flex;align-items:center;position:relative;gap:13px;padding:10px 12px;margin:0;cursor:pointer;border:1px solid transparent;border-radius:11px;text-align:left}
#prModes label:hover{background:#f6f9f6}
#prModes label.pr-on{border-color:#739682;background:var(--light)}
#prModes label strong{font-size:15px;color:var(--ink);font-weight:650}
#prModes label span{display:block}
#prModes label>span:nth-child(2){flex:1}
#prModes .pr-icon{display:grid;place-items:center;background:#f3f6f4;color:var(--ink);width:36px;height:36px;flex-shrink:0;border-radius:9px}
#prModes .pr-on .pr-icon{background:var(--ink);color:white}
#prModes input[type="radio"]{padding:0;width:16px;height:16px;border-radius:50%;border:1px solid #99aca1;flex-shrink:0;cursor:pointer;outline:none}
#prModes input[type="radio"]:checked{border:5px solid var(--ink);background:white}
#readingStudyView #prSelection{margin:10px 0 16px}
#prScope{display:grid;gap:6px}
#prScope button{display:flex;justify-content:space-between;align-items:center;font-weight:500;padding:9px 12px}
#prScope button b{font-weight:600;font-variant-numeric:tabular-nums}
#prScope button::before{content:'';width:8px;height:8px;background:#67927a;border-radius:50%;margin-right:10px}
#prScope button[data-scope=due]::before{background:#cf8a3e}
#prScope button[data-scope=missed]::before{background:#bd6d59}
#prScope button b{margin-left:auto}
#prScope button[aria-pressed=true]{font-weight:650}
.pr-count{display:grid;grid-template-columns:repeat(5,1fr);gap:6px}
#readingStudyView .pr-count button{padding:8px 2px}
#readingStudyView #prStart{width:100%;margin:22px 0 10px;min-height:48px;font-size:16px}
#prStorage{padding:18px 4px 0;text-align:center}
#prRun,#prResult{max-width:820px;margin:12px auto}
.pr-status{font-size:14px;color:var(--ink);flex-wrap:wrap}
#prBar{appearance:none;border:0;border-radius:6px;background:#e2ebe5;width:100%;height:6px;display:block;margin:12px 0 20px;overflow:hidden;accent-color:var(--ink)}
#prBar::-webkit-progress-bar{background:#e2ebe5}
#prBar::-webkit-progress-value{background:var(--ink)}
#readingStudyView .pr-card{padding:clamp(18px,4vw,38px)}
#readingStudyView .pr-card h2{font-size:clamp(26px,3.5vw,36px);line-height:1.25}
#readingStudyView .pr-card .pr-overline{font-size:12px;color:#426757;font-weight:700;letter-spacing:.08em;text-transform:uppercase;margin-bottom:10px}
#readingStudyView .pr-card .pr-body,#readingStudyView #prQuestion.pr-note{font:400 17px/1.65 var(--serif);letter-spacing:0;color:var(--text)}
#prInputs{margin-top:22px;display:grid;gap:12px}
#prInputs:empty,#prResponse:empty,#prReview:empty{display:none}
#prInputs label{font-size:14px;font-weight:600;line-height:1.5;color:var(--ink);display:block}
#prInputs textarea{display:block;width:100%;resize:vertical;margin-top:5px;min-height:62px;font-size:15px;font-weight:400;line-height:1.4}
#prInputs textarea::placeholder{color:#697b74}
#prInputs textarea:read-only{background:#f8faf9}
#prInputs button{display:flex;align-items:baseline;gap:12px;text-align:left;line-height:1.55;padding:13px 15px;font-size:15px;font-weight:500}
#prInputs button b{color:var(--sub);font-size:13px}
#prInputs .pr-right{background:#e8f3e8;color:var(--ink);border-color:#689477}
#prInputs .pr-wrong,#readingStudyView button.pr-wrong{background:#fff4ed;color:var(--bad);border-color:#dfb49f}
#readingStudyView .pr-passage{font:20px/2.05 var(--serif)}
#prInputs input.pr-gap{display:inline-block;margin:0 3px;padding:4px 7px;background:#fafbf9;border:0;border-bottom:2px solid #789483;border-radius:4px;font:17px/1.4 var(--serif);width:8.5em}
#prInputs input.pr-gap.pr-right{border-color:#226443;background:#e8f3e8}
#prInputs input.pr-gap.pr-wrong{border-color:#b45334;background:#fff0e6}
#prResponse{margin-top:20px;font-weight:600;color:var(--ink)}
#prResponse.pr-wrong{color:var(--bad)}
#prReference{background:#f4f7f3;border-radius:12px;margin-top:14px;padding:18px 20px;color:var(--text)}
#prReference strong{color:var(--ink);font-size:17px}
#readingStudyView #prReference p{line-height:1.6;margin:7px 0;white-space:pre-line}
#prReference h3{margin-top:13px}
.pr-actions{justify-content:flex-start;flex-wrap:wrap;margin-top:22px}
#readingStudyView #prSummary{margin:10px 0}
#readingStudyView #prReview{padding:6px 0 0 22px;margin-top:20px;border-top:1px solid var(--line)}
#prReview li{margin-top:10px}
@media(max-width:770px){
 .pr-grid{grid-template-columns:minmax(0,1fr);gap:14px}
 .pr-box{padding:18px}
 .pr-intro{padding:20px;min-height:0;margin-bottom:14px}
 .pr-art{display:none}
 #prModes label{gap:10px;padding:9px}
 .pr-brand{font-size:21px;gap:7px}
 .pr-brand svg{width:26px}
 #readingStudyView .pr-link{padding:7px 9px;font-size:13px}
 #readingStudyView #prInputs textarea{font-size:16px}
}
@media(max-width:400px){#prModes .pr-icon{display:none}.pr-brand svg{display:none}}

</style>

<div class="reading-page" id="readingPage">
  {% assign items = site.data.reading %}

  <div class="reading-library-view" id="readingLibraryView">
    <section class="reading-hero">
      <div>
        <h1 class="reading-hero-title">Paper library</h1>
        <p class="reading-hero-copy">Filter the library, then start a test using these papers.</p>
      </div>
      <div class="reading-hero-actions">
        <a class="reading-soft-btn" href="#readingFilters">Find papers</a>
        <a class="reading-primary-btn" id="readingOpenGames" href="#study-games">Practice these papers →</a>
      </div>
    </section>

    <section class="reading-stats" aria-label="Reading library statistics">
      <div class="reading-stat-card">
        <div class="reading-stat-label">Library</div>
        <div class="reading-stat-value" id="readingStatTotal">—</div>
        <div class="reading-stat-sub">total papers</div>
      </div>
      <div class="reading-stat-card">
        <div class="reading-stat-label">Current view</div>
        <div class="reading-stat-value" id="readingStatShown">—</div>
        <div class="reading-stat-sub">matching results</div>
      </div>
      <div class="reading-stat-card">
        <div class="reading-stat-label">Years</div>
        <div class="reading-stat-value" id="readingStatYears">—</div>
        <div class="reading-stat-sub">publication range</div>
      </div>
    </section>

    <section class="reading-panel" id="readingFilters" aria-label="Paper search and filters">
      <div class="reading-panel-head">
        <div>
          <h2 class="reading-panel-title">Find papers</h2>
          <p class="reading-panel-note">Search by keyword, author initials, year or journal. Each test uses matching papers with enough information.</p>
        </div>
        <button id="readingResetFilters" class="reading-secondary-btn" type="button">Clear all</button>
      </div>

      <div class="reading-filter-stack">
        <div class="reading-filter-row-main">
          <label class="reading-field reading-field-search" for="readingQuery">
            <span>Search</span>
            <input id="readingQuery" type="search" placeholder="Author / title / keyword / PDF file…" autocomplete="off">
          </label>
        </div>

        <div class="reading-filter-row-small">
          <label class="reading-field" for="readingInitialInput">
            <span>Author initials</span>
            <input id="readingInitialInput" type="text" inputmode="latin" placeholder="G R Y" aria-label="Author initials">
          </label>

          <label class="reading-field" for="readingYearInput">
            <span>Year</span>
            <input id="readingYearInput" type="text" inputmode="numeric" list="readingYearOptions" placeholder="2023 or 2020-2024" aria-label="Publication year">
            <datalist id="readingYearOptions"></datalist>
          </label>

          <div class="reading-field">
            <div class="reading-field-label">Journal</div>
            <details class="reading-journal-select" id="readingJournalDetails">
              <summary class="reading-journal-summary"><span id="readingJournalSummaryText">All</span></summary>
              <div class="reading-journal-menu" id="readingJournalMenu">
                <label class="reading-journal-option">
                  <input id="readingJournalAll" type="checkbox" checked>
                  <span>All journals</span>
                </label>
                <div id="readingJournalOptions"></div>
              </div>
            </details>
          </div>
        </div>
      </div>

      <details class="reading-advanced">
        <summary>A–Z initial picker</summary>
        <div class="reading-letter-grid" id="readingLetterButtons" aria-label="Author initials A to Z"></div>
      </details>

      <div class="reading-active-filters" id="readingActiveFilters" hidden></div>
      <div class="reading-count" id="readingCount"></div>
      <a class="reading-primary-btn" style="margin-top:12px" href="#study-games">Practice these papers →</a>
      <div class="reading-empty" id="readingEmpty">No matching papers. Try clearing one filter or using a broader keyword.</div>
    </section>

    <div class="reading-content-grid">
      <main class="reading-main">
        <details class="reading-picker">
          <summary>
            <span>Review picker</span>
            <span class="reading-picker-subtitle">Pick up to 10 PDFs from current results</span>
          </summary>
          <div class="reading-picker-body">
            <div class="reading-random-row">
              <button id="readingRandomBtn" type="button">Pick PDFs</button>
              <button id="readingCopyBtn" type="button" disabled>Copy names</button>
              <button id="readingDownloadNamesBtn" type="button" disabled>Download names</button>
              <button id="readingCopyDownloadBtn" type="button" disabled>Copy + download</button>
            </div>
            <div class="reading-random-status" id="readingRandomStatus" aria-live="polite"></div>
            <ol id="readingRandomList"></ol>
          </div>
        </details>

        <div class="reading-library-toolbar" aria-label="Library controls">
          <div class="reading-toolbar-left">
            <span class="reading-toolbar-label">Sort</span>
            <select class="reading-sort-select" id="readingSortSelect" aria-label="Sort papers">
              <option value="added_desc" selected>Recently added</option>
              <option value="added_asc">Oldest added</option>
              <option value="title">Title A–Z</option>
              <option value="year_desc">Year newest</option>
              <option value="year_asc">Year oldest</option>
              <option value="journal">Journal</option>
              <option value="file">PDF name</option>
            </select>
          </div>
          <div class="reading-toolbar-right">
            <button class="reading-toolbar-btn" id="readingCompactToggle" type="button" aria-pressed="false">Compact cards</button>
            <button class="reading-toolbar-btn" id="readingCopyVisibleBtn" type="button">Copy current PDF names</button>
          </div>
        </div>

        <h2 class="reading-section-title" id="library">Library</h2>

        {% if items and items.size > 0 %}
          {% for p in items %}
            {% assign paper_authors = "" %}
            {% if p.author %}
              {% assign paper_authors = p.author %}
            {% elsif p.authors %}
              {% assign paper_authors = p.authors | join: ", " %}
            {% endif %}

            <article class="reading-entry"
                 data-search="{{ paper_authors | escape }} {{ p.title | escape }} {{ p.file | escape }} {{ p.desc | escape }}"
                 data-author="{{ paper_authors | escape }}"
                 data-title="{{ p.title | escape }}"
                 data-file="{{ p.file | escape }}"
                 data-journal="{{ p.journal | escape }}"
                 data-year="{{ p.year | escape }}"
                 data-abstract="{{ p.abstract | strip_html | escape }}"
                 data-desc="{{ p.desc | strip_html | escape }}">
              <div class="reading-entry-top">
                <div>
                  <div class="reading-title">{{ p.title | escape }}</div>
                  {% if paper_authors and paper_authors != "" %}
                    <p class="reading-author"><strong>Author:</strong> {{ paper_authors | escape }}</p>
                  {% endif %}
                  {% if p.file and p.file != "" %}
                  <p class="reading-file">
                    <strong>File:</strong>
                    <a href="{% include pdf_href.html pdf=p.file %}">{% include pdf_label.html pdf=p.file %}</a>
                  </p>
                  {% endif %}
                </div>
                <div class="reading-card-meta" data-card-meta></div>
              </div>

              <details class="reading-note">
                <summary>Quick note</summary>
                <p class="reading-desc">{{ p.desc | default: p.abstract }}</p>
              </details>
            </article>
          {% endfor %}
        {% else %}
          <article class="reading-entry">
            <div class="reading-title">No papers yet.</div>
            <p class="reading-desc">Add entries to <code>_data/reading.yml</code> and upload PDFs to <code>reading/library/</code>.</p>
          </article>
        {% endif %}
      </main>

      <aside class="reading-side" aria-labelledby="readingGuideTitle">
        <div class="reading-side-title" id="readingGuideTitle">Matching PDFs</div>
        <p class="reading-side-hint">A focused PDF directory appears here after filtering. Use it to jump to papers quickly.</p>
        <div class="reading-guide-count" id="readingGuideCount"></div>
        <ul class="reading-guide-list" id="readingGuideList"></ul>
      </aside>
    </div>
  </div>


  <section class="reading-study-view" id="readingStudyView" aria-label="Paper recall" hidden>
    <div class="pr-top">
      <div class="pr-brand">
        <svg width="31" height="31" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="1.8" aria-hidden="true">
          <path d="M16 9Q10 5 3 6v19q7-1 13 3 6-4 13-3V6q-7-1-13 3v19" stroke-linejoin="round"/>
          <path d="M7 11q3 0 6 1.6M7 15q3 0 6 1.6M20 3v14l3-2.8 3 2.8V3Z" stroke-linejoin="round"/>
        </svg>
        Paper Recall
      </div>
      <a class="pr-link" id="readingBackToLibrary" href="#readingFilters">Paper library <span aria-hidden="true">↗</span></a>
      <button class="pr-link" id="prExit" type="button" hidden>End session</button>
    </div>

    <div id="prHome">
      <div class="pr-intro">
        <div>
          <h1 tabindex="-1" id="prWelcome">What do you remember?</h1>
          <p>Test yourself before opening your notes. Return to the papers you missed.</p>
        </div>
        <svg class="pr-art" viewBox="0 0 260 138" fill="none" aria-hidden="true" stroke="currentColor" stroke-width="1.65" stroke-linecap="round" stroke-linejoin="round">
          <g transform="translate(8 3)">
            <path d="M28 112h194m-128 7h44m7 0h18" opacity=".4"/>
            <g transform="rotate(-9 115 70)">
              <path d="M47 32H165V108H47z" fill="#bad1b9"/>
              <path d="M56 24H174V101H56z" fill="#f9f7eb"/>
              <path d="M66 39h40m-40 8h54m-54 8h25" opacity=".5"/>
            </g>
            <g transform="rotate(7 145 70)">
              <rect x="85" y="25" width="117" height="79" rx="3" fill="#fffef8"/>
              <path d="M98 42h42" stroke-width="3.5"/>
              <path d="M98 52h73m-73 7h61m-61 7h69m-69 7h54m-54 7h35" opacity=".55"/>
              <path d="M174 25v25l7-5 7 5V25Z" fill="#e5a866"/>
              <path d="m169 82 5 5 12-14" stroke-width="3"/>
            </g>
            <path d="M213 40l14-7m-18 1 7-12m0 25 14 1M33 62l-9-4m10 12-12 2"/>
          </g>
        </svg>
      </div>
      <div class="pr-grid">
        <section class="pr-box" aria-labelledby="prModeTitle">
          <h2 id="prModeTitle">Choose a test</h2>
          <div id="prModes" role="radiogroup" aria-labelledby="prModeTitle"></div>
        </section>
        <aside class="pr-box pr-plan" aria-label="Practice settings">
          <div class="pr-between"><h2>Your session</h2><a id="prFilters" href="#readingFilters">Filter papers</a></div>
          <p class="pr-small" id="prSelection"></p>
          <div id="prScope" role="group" aria-label="Papers to practise">
            <button type="button" data-scope="all">All papers <b>0</b></button>
            <button type="button" data-scope="due">Due for review <b>0</b></button>
            <button type="button" data-scope="missed">Missed <b>0</b></button>
          </div>
          <h3>Questions</h3>
          <div class="pr-count" role="group" aria-label="Maximum questions">
            <button type="button" data-n="5">5</button>
            <button type="button" data-n="10">10</button>
            <button type="button" data-n="15">15</button>
            <button type="button" data-n="25">25</button>
            <button type="button" data-n="all">All</button>
          </div>
          <button id="prStart" type="button" class="pr-primary">Start practice</button>
          <div id="prHint" class="pr-small" role="status"></div>
        </aside>
      </div>
    </div>

    <section id="prRun" hidden>
      <div class="pr-between pr-status"><span id="prRunMode"></span><span id="prProgress"></span></div>
      <progress value="0" id="prBar" aria-label="Session progress" max="1"></progress>
      <div class="pr-box pr-card">
        <p class="pr-overline" id="prPrompt"></p>
        <h2 id="prQuestion" tabindex="-1"></h2>
        <div id="prInputs"></div>
        <div id="prResponse" role="status"></div>
        <div id="prReference" hidden></div>
        <div id="prActions" class="pr-actions"></div>
      </div>
    </section>
    <section class="pr-box pr-card" id="prResult" hidden>
      <p class="pr-overline" id="prResultLabel"></p>
      <h2 id="prScore" tabindex="-1"></h2>
      <p class="pr-body" id="prSummary"></p>
      <div id="prRetry" class="pr-actions"></div>
      <ol id="prReview"></ol>
    </section>
    <div id="prStorage" class="pr-small" role="status">Review history is saved in this browser. Your written answers stay on screen only.</div>
  </section>
</div>

<script>
(function(){
  const libraryView = document.getElementById('readingLibraryView');
  const studyView = document.getElementById('readingStudyView');

  const backToLibraryBtn = document.getElementById('readingBackToLibrary');

  const input = document.getElementById('readingQuery');
  const entries = Array.from(document.querySelectorAll('.reading-entry'));
  const count = document.getElementById('readingCount');
  const empty = document.getElementById('readingEmpty');

  const initialInput = document.getElementById('readingInitialInput');
  const letterButtonsWrap = document.getElementById('readingLetterButtons');

  const yearInput = document.getElementById('readingYearInput');
  const yearOptions = document.getElementById('readingYearOptions');

  const journalDetails = document.getElementById('readingJournalDetails');
  const journalSummaryText = document.getElementById('readingJournalSummaryText');
  const journalAll = document.getElementById('readingJournalAll');
  const journalOptionsWrap = document.getElementById('readingJournalOptions');
  const resetFiltersBtn = document.getElementById('readingResetFilters');
  const activeFiltersWrap = document.getElementById('readingActiveFilters');

  const guideCount = document.getElementById('readingGuideCount');
  const guideList = document.getElementById('readingGuideList');

  const randomBtn = document.getElementById('readingRandomBtn');
  const copyBtn = document.getElementById('readingCopyBtn');
  const downloadNamesBtn = document.getElementById('readingDownloadNamesBtn');
  const copyDownloadBtn = document.getElementById('readingCopyDownloadBtn');
  const randomList = document.getElementById('readingRandomList');
  const randomStatus = document.getElementById('readingRandomStatus');

  const statTotal = document.getElementById('readingStatTotal');
  const statShown = document.getElementById('readingStatShown');
  const statYears = document.getElementById('readingStatYears');
  const sortSelect = document.getElementById('readingSortSelect');
  const libraryTitle = document.getElementById('library');
  const compactToggle = document.getElementById('readingCompactToggle');
  const copyVisibleBtn = document.getElementById('readingCopyVisibleBtn');

  if (!input) return;

  const alphabet = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ'.split('');
  const maxGuideItems = 45;

  let selectedPDFs = [];
  let selectedDate = '';
  let selectedFilterSummary = '';
  let compactMode = false;
  let selectedInitials = new Set();
  let selectedJournals = new Set();
  let letterButtons = [];
  let journalCheckboxes = [];
  let lastVisibleItems = [];

  function fmtCount(value){
    return Number(value || 0).toLocaleString('en-US');
  }

  function norm(x){
    return (x || '')
      .toString()
      .normalize('NFD')
      .replace(/[\u0300-\u036f]/g, '')
      .toLowerCase()
      .replace(/\s+/g, ' ')
      .trim();
  }

  function cleanSeed(x){
    return (x || '')
      .toString()
      .replace(/\.pdf$/i, '')
      .replace(/[_–—-]+/g, ' ')
      .replace(/\b(et al|and|with|by)\b/ig, ' ')
      .replace(/\s+/g, ' ')
      .trim();
  }


  function pdfLabelFromValue(value){
    let raw = (value || '').toString().trim();
    if (!raw) return '';

    const noQuery = raw.split('?')[0].split('#')[0];
    const lastPart = noQuery.split('/').filter(Boolean).pop() || raw;

    let decoded = lastPart;
    try {
      decoded = decodeURIComponent(lastPart);
    } catch (err) {
      decoded = lastPart;
    }

    return decoded
      .replace(/\.pdf$/i, '')
      .replace(/\s+/g, ' ')
      .trim();
  }

  function uniqueSorted(values){
    return Array.from(new Set(values.filter(Boolean))).sort((a, b) => a.localeCompare(b));
  }

  function excerpt(text, maxLength){
    const value = (text || '').replace(/\s+/g, ' ').trim();
    if (value.length <= maxLength) return value;
    return value.slice(0, Math.max(0, maxLength - 1)).trim() + '…';
  }

  function practiceTitle(title){
    const value = (title || '').replace(/\s+/g, ' ').trim();
    if (!value) return '';

    function tidyTopic(topic){
      return (topic || '')
        .replace(/^\s*[-–—:;|]+\s*/, '')
        .replace(/\s+/g, ' ')
        .trim();
    }

    // Standard format: Authors (JOURNAL, YEAR) - Paper Topic
    // Also handles missing separators: Authors (JOURNAL, YEAR) Paper Topic
    const afterJournalYear = value.match(/\([^)]*(?:19|20)\d{2}[^)]*\)\s*(?:[-–—:;|]\s*)?(.+)$/);
    if (afterJournalYear && tidyTopic(afterJournalYear[1])) return tidyTopic(afterJournalYear[1]);

    // Fallback for entries that use a parenthetical marker without a year
    // but still include a separator, for example: Authors (JOURNAL) - Topic.
    const afterParenthesis = value.match(/\([^)]*\)\s*[-–—:;|]\s*(.+)$/);
    if (afterParenthesis && tidyTopic(afterParenthesis[1])) return tidyTopic(afterParenthesis[1]);

    // Final fallback: remove the author prefix before a spaced dash.
    const dashParts = value.split(/\s+[-–—]\s+/);
    if (dashParts.length > 1) return tidyTopic(dashParts.slice(1).join(' - '));

    return value;
  }

  function parseInitialSet(value){
    const letters = (value || '')
      .toString()
      .normalize('NFD')
      .replace(/[\u0300-\u036f]/g, '')
      .toUpperCase()
      .match(/[A-Z]/g) || [];

    return new Set(uniqueSorted(letters));
  }

  function syncInitialInput(){
    if (initialInput) {
      initialInput.value = Array.from(selectedInitials).sort().join(' ');
    }
  }

  function parseFileMeta(file){
    const base = (file || '').toString().replace(/\.pdf$/i, '');
    const parts = base.split('_').map(part => part.trim()).filter(Boolean);
    let year = '';
    let journal = '';
    let authorParts = [];

    for (let i = parts.length - 1; i >= 0; i -= 1) {
      const yearMatch = parts[i].match(/(?:19|20)\d{2}/);

      if (yearMatch) {
        year = yearMatch[0];
        journal = i > 0 ? parts[i - 1].toUpperCase() : '';
        authorParts = i > 1 ? parts.slice(0, i - 1) : [];
        break;
      }
    }

    return { year, journal, authorParts };
  }

  function initialsFromAuthorParts(parts){
    const initials = [];

    for (const part of parts || []) {
      const match = part
        .toString()
        .normalize('NFD')
        .replace(/[\u0300-\u036f]/g, '')
        .match(/[A-Za-z]/);

      if (match) initials.push(match[0].toUpperCase());
    }

    return uniqueSorted(initials);
  }

  function initialsFromAuthorField(author){
    const words = cleanSeed(author)
      .normalize('NFD')
      .replace(/[\u0300-\u036f]/g, '')
      .match(/[A-Za-z]+/g) || [];

    return uniqueSorted(words.map(word => word.charAt(0).toUpperCase()));
  }

  function firstInitialFromText(text){
    const match = cleanSeed(text)
      .normalize('NFD')
      .replace(/[\u0300-\u036f]/g, '')
      .match(/[A-Za-z]/);

    return match ? match[0].toUpperCase() : '';
  }

  function formatAuthorParts(parts){
    return (parts || []).filter(Boolean).join(', ');
  }

  function getEntryData(el){
    const link = el.querySelector('.reading-file a');
    const titleNode = el.querySelector('.reading-title');
    const descNode = el.querySelector('.reading-desc');
    const author = (el.getAttribute('data-author') || '').trim();
    const title = (el.getAttribute('data-title') || (titleNode ? titleNode.textContent : '') || '').trim();

    // rawFile may be a Dropbox URL after migration.
    // linkLabel is the visible short label rendered by pdf_label.html.
    // item.file is intentionally kept as the short display name so that
    // Matching PDFs, Pick PDFs, Copy names, Download names, and Paper Practice
    // all show Bernanke_Gertler_AER_1989 instead of the long Dropbox URL.
    const rawFile = (el.getAttribute('data-file') || '').trim();
    const linkLabel = (link ? link.textContent : '').trim();
    const file = pdfLabelFromValue(linkLabel || rawFile);
    const fileRaw = rawFile || file;

    const desc = (el.getAttribute('data-desc') ?? (descNode ? descNode.textContent : '')).trim();
    const abstract = (el.dataset.abstract || '').trim();
    const target = link ? link.getAttribute('href') : '';
    const href = target && /^https?:$/.test(link.protocol) ? target : '';
    if (link && !href) link.removeAttribute('href');
    const meta = parseFileMeta(file);
    const citation = title.match(/^(.+?)\s*\(([^()]*?)\s*[, ]?\s*((?:19|20)\d{2})\)[ \t]*[-–—:;|]?[ \t]*.+$/);
    const journalText = citation ? citation[2].replace(/[\s,]+$/,'').trim() : '';
    meta.year = (el.dataset.year || '').trim() || meta.year || (citation ? citation[3] : '');
    meta.journal = (el.dataset.journal || '').trim() || meta.journal || journalText;

    let initials = initialsFromAuthorParts(meta.authorParts);

    if (initials.length === 0 && author) {
      initials = initialsFromAuthorField(author);
    }

    if (initials.length === 0) {
      const fallbackInitial = firstInitialFromText(title || file);
      initials = fallbackInitial ? [fallbackInitial] : [];
    }

    const fileAuthorLabel = formatAuthorParts(meta.authorParts);
    const authorDisplay = author || fileAuthorLabel || (citation ? citation[1].trim() : '');
    const searchText = [
      author,
      fileAuthorLabel,
      title,
      file,
      fileRaw,
      meta.journal,
      meta.year,
      desc,
      abstract,
      el.textContent
    ].join(' ');

    return {
      el,
      author,
      authorDisplay,
      title,
      shortTitle: practiceTitle(title),
      file,
      fileRaw,
      desc,
      abstract,
      href,
      initials,
      year: meta.year,
      journal: meta.journal,
      search: norm(searchText),
      sortKey: norm(`${authorDisplay || title || file} ${meta.year} ${meta.journal} ${file}`)
    };
  }

  const paperData = entries
    .map(getEntryData)
    .filter(item => item.el.hasAttribute("data-title") && (item.title || (item.href && item.file)));

  paperData.forEach((item, index) => {
    item.originalIndex = index;
  });

  const dataByElement = new Map(paperData.map(item => [item.el, item]));

  function addCardPill(wrap, text){
    if (!wrap || !text) return;

    const pill = document.createElement('span');
    pill.className = 'reading-pill';
    pill.textContent = text;
    wrap.appendChild(pill);
  }

  function hydrateCardMeta(){
    for (const item of paperData) {
      const wrap = item.el.querySelector('[data-card-meta]');
      if (!wrap) continue;

      wrap.innerHTML = '';
      addCardPill(wrap, item.journal);
      addCardPill(wrap, item.year);
    }
  }

  function parseYearFilter(value){
    const raw = (value || '').toString();
    let remaining = raw;
    const years = new Set();
    const ranges = [];
    const rangeRegex = /((?:19|20)\d{2})\s*[-–—]\s*((?:19|20)\d{2})/g;
    let rangeMatch;

    while ((rangeMatch = rangeRegex.exec(raw)) !== null) {
      const start = Number(rangeMatch[1]);
      const end = Number(rangeMatch[2]);

      if (Number.isFinite(start) && Number.isFinite(end)) {
        ranges.push({
          start: Math.min(start, end),
          end: Math.max(start, end)
        });
      }
    }

    remaining = remaining.replace(rangeRegex, ' ');

    const yearMatches = remaining.match(/(?:19|20)\d{2}/g) || [];
    for (const year of yearMatches) years.add(year);

    return {
      raw: raw.trim(),
      years,
      ranges,
      hasFilter: years.size > 0 || ranges.length > 0
    };
  }

  function yearMatches(itemYear, yearFilter){
    if (!yearFilter.hasFilter) return true;
    if (!itemYear) return false;

    const numericYear = Number(itemYear);
    if (yearFilter.years.has(itemYear)) return true;

    for (const range of yearFilter.ranges) {
      if (numericYear >= range.start && numericYear <= range.end) return true;
    }

    return false;
  }

  function getFilters(){
    return {
      q: norm(input.value),
      rawSearch: (input.value || '').trim(),
      initials: new Set(selectedInitials),
      yearFilter: parseYearFilter(yearInput ? yearInput.value : ''),
      journals: new Set(selectedJournals)
    };
  }

  function hasActiveFilters(filters){
    return Boolean(
      filters.rawSearch ||
      filters.initials.size ||
      filters.yearFilter.hasFilter ||
      filters.journals.size
    );
  }

  function matchesSearch(item, filters){
    return !filters.q || item.search.includes(filters.q);
  }

  function matchesInitials(item, filters){
    if (!filters.initials.size) return true;

    for (const letter of filters.initials) {
      if (item.initials.includes(letter)) return true;
    }

    return false;
  }

  function matchesJournal(item, filters){
    return !filters.journals.size || filters.journals.has(item.journal);
  }

  function itemMatches(item, filters){
    return matchesSearch(item, filters) &&
      matchesInitials(item, filters) &&
      yearMatches(item.year, filters.yearFilter) &&
      matchesJournal(item, filters);
  }

  function itemMatchesIgnoringInitials(item, filters){
    return matchesSearch(item, filters) &&
      yearMatches(item.year, filters.yearFilter) &&
      matchesJournal(item, filters);
  }

  function itemMatchesIgnoringJournal(item, filters){
    return matchesSearch(item, filters) &&
      matchesInitials(item, filters) &&
      yearMatches(item.year, filters.yearFilter);
  }

  function compareBySortMode(a, b){
    const mode = sortSelect ? sortSelect.value : 'added_desc';

    if (mode === 'added_desc' || mode === 'added_asc') {
      const ai = Number.isFinite(a.originalIndex) ? a.originalIndex : 0;
      const bi = Number.isFinite(b.originalIndex) ? b.originalIndex : 0;
      const diff = mode === 'added_desc' ? bi - ai : ai - bi;
      if (diff !== 0) return diff;
      return a.sortKey.localeCompare(b.sortKey);
    }

    if (mode === 'year_desc' || mode === 'year_asc') {
      const ay = Number(a.year || 0);
      const by = Number(b.year || 0);
      const diff = mode === 'year_desc' ? by - ay : ay - by;
      if (diff !== 0) return diff;
      return a.sortKey.localeCompare(b.sortKey);
    }

    if (mode === 'journal') {
      return `${a.journal || 'ZZZ'} ${a.year || ''} ${a.sortKey}`.localeCompare(`${b.journal || 'ZZZ'} ${b.year || ''} ${b.sortKey}`);
    }

    if (mode === 'file') {
      return norm(a.file).localeCompare(norm(b.file));
    }

    return a.sortKey.localeCompare(b.sortKey);
  }

  function getFilteredItems(){
    const filters = getFilters();
    return paperData
      .filter(item => itemMatches(item, filters))
      .sort(compareBySortMode);
  }

  function getAvailableInitialCounts(filters){
    const counts = new Map();

    for (const item of paperData) {
      if (!itemMatchesIgnoringInitials(item, filters)) continue;

      for (const letter of item.initials) {
        counts.set(letter, (counts.get(letter) || 0) + 1);
      }
    }

    return counts;
  }

  function getJournalCounts(filters){
    const counts = new Map();

    for (const item of paperData) {
      if (!item.journal) continue;
      if (!itemMatchesIgnoringJournal(item, filters)) continue;
      counts.set(item.journal, (counts.get(item.journal) || 0) + 1);
    }

    return counts;
  }

  function buildLetterButtons(){
    if (!letterButtonsWrap) return;

    letterButtonsWrap.innerHTML = '';
    letterButtons = [];

    for (const letter of alphabet) {
      const btn = document.createElement('button');
      btn.type = 'button';
      btn.className = 'reading-letter-btn';
      btn.dataset.letter = letter;
      btn.textContent = letter;
      btn.setAttribute('aria-pressed', 'false');
      btn.addEventListener('click', () => {
        if (selectedInitials.has(letter)) {
          selectedInitials.delete(letter);
        } else {
          selectedInitials.add(letter);
        }

        syncInitialInput();
        update();
      });

      letterButtonsWrap.appendChild(btn);
      letterButtons.push(btn);
    }
  }

  function updateLetterButtons(filters){
    const counts = getAvailableInitialCounts(filters);

    for (const btn of letterButtons) {
      const letter = btn.dataset.letter;
      const countForLetter = counts.get(letter) || 0;
      const isActive = selectedInitials.has(letter);
      const hasMatches = countForLetter > 0;

      btn.disabled = !hasMatches && !isActive;
      btn.classList.toggle('is-active', isActive);
      btn.setAttribute('aria-pressed', isActive ? 'true' : 'false');
      btn.title = hasMatches
        ? `${countForLetter} PDF${countForLetter === 1 ? '' : 's'} with author initial ${letter}`
        : `No PDFs found for author initial ${letter} under the current filters`;
    }
  }

  function buildYearOptions(){
    if (!yearOptions) return;

    const years = uniqueSorted(paperData.map(item => item.year)).sort((a, b) => Number(b) - Number(a));
    yearOptions.innerHTML = '';

    for (const year of years) {
      const option = document.createElement('option');
      option.value = year;
      yearOptions.appendChild(option);
    }
  }

  function buildJournalOptions(){
    if (!journalOptionsWrap) return;

    const journals = uniqueSorted(paperData.map(item => item.journal));
    journalOptionsWrap.innerHTML = '';
    journalCheckboxes = [];

    if (journals.length === 0) {
      const emptyMsg = document.createElement('div');
      emptyMsg.className = 'reading-journal-option is-muted';
      emptyMsg.textContent = 'No journal codes detected.';
      journalOptionsWrap.appendChild(emptyMsg);
      return;
    }

    for (const journal of journals) {
      const label = document.createElement('label');
      const checkbox = document.createElement('input');
      const text = document.createElement('span');

      label.className = 'reading-journal-option';
      checkbox.type = 'checkbox';
      checkbox.value = journal;
      checkbox.dataset.journal = journal;
      text.textContent = journal;

      checkbox.addEventListener('change', () => {
        if (checkbox.checked) {
          selectedJournals.add(journal);
        } else {
          selectedJournals.delete(journal);
        }

        update();
      });

      label.appendChild(checkbox);
      label.appendChild(text);
      journalOptionsWrap.appendChild(label);
      journalCheckboxes.push({ journal, checkbox, label, text });
    }
  }

  function updateJournalOptions(filters){
    const counts = getJournalCounts(filters);

    if (journalAll) journalAll.checked = selectedJournals.size === 0;

    for (const option of journalCheckboxes) {
      const countForJournal = counts.get(option.journal) || 0;
      const isActive = selectedJournals.has(option.journal);
      const hasMatches = countForJournal > 0;

      option.checkbox.checked = isActive;
      option.checkbox.disabled = !hasMatches && !isActive;
      option.label.classList.toggle('is-muted', !hasMatches && !isActive);
      option.text.textContent = hasMatches ? `${option.journal} (${countForJournal})` : option.journal;
    }

    if (!journalSummaryText) return;

    if (selectedJournals.size === 0) {
      journalSummaryText.textContent = 'All';
    } else if (selectedJournals.size === 1) {
      journalSummaryText.textContent = Array.from(selectedJournals)[0];
    } else {
      journalSummaryText.textContent = `${selectedJournals.size} selected`;
    }
  }

  function readableFilterSummary(filters){
    const parts = [];

    if (filters.rawSearch) parts.push(`search “${filters.rawSearch}”`);
    if (filters.initials.size) parts.push(`initials ${Array.from(filters.initials).sort().join(', ')}`);
    if (filters.yearFilter.raw) parts.push(`years ${filters.yearFilter.raw}`);
    if (filters.journals.size) parts.push(`journals ${Array.from(filters.journals).sort().join(', ')}`);

    return parts.length ? parts.join('; ') : 'no active filters';
  }

  function renderActiveFilters(filters){
    if (!activeFiltersWrap) return;

    activeFiltersWrap.innerHTML = '';

    if (!hasActiveFilters(filters)) {
      activeFiltersWrap.hidden = true;
      return;
    }

    activeFiltersWrap.hidden = false;

    function addChip(label, onRemove){
      const chip = document.createElement('button');
      const text = document.createElement('span');
      const close = document.createElement('strong');

      chip.type = 'button';
      chip.className = 'reading-filter-chip';
      text.textContent = label;
      close.textContent = '×';

      chip.appendChild(text);
      chip.appendChild(close);
      chip.addEventListener('click', onRemove);
      activeFiltersWrap.appendChild(chip);
    }

    if (filters.rawSearch) {
      addChip(`Search: ${filters.rawSearch}`, () => {
        input.value = '';
        update();
      });
    }

    for (const letter of Array.from(filters.initials).sort()) {
      addChip(`Initial: ${letter}`, () => {
        selectedInitials.delete(letter);
        syncInitialInput();
        update();
      });
    }

    if (filters.yearFilter.raw) {
      addChip(`Year: ${filters.yearFilter.raw}`, () => {
        if (yearInput) yearInput.value = '';
        update();
      });
    }

    for (const journal of Array.from(filters.journals).sort()) {
      addChip(`Journal: ${journal}`, () => {
        selectedJournals.delete(journal);
        update();
      });
    }
  }

  function makeGuideMeta(item){
    const parts = [];
    if (item.authorDisplay) parts.push(item.authorDisplay);

    const tags = [item.journal, item.year].filter(Boolean).join(', ');
    if (tags) parts.push(tags);

    return parts.join(' · ');
  }

  function updateStats(visibleItems){
    if (statTotal) statTotal.textContent = fmtCount(paperData.length);
    if (statShown) statShown.textContent = fmtCount(visibleItems.length);


    if (statYears) {
      const years = paperData
        .map(item => Number(item.year))
        .filter(year => Number.isFinite(year) && year > 0);

      if (years.length) {
        const minYear = Math.min.apply(null, years);
        const maxYear = Math.max.apply(null, years);
        statYears.textContent = minYear === maxYear ? String(maxYear) : `${minYear}–${maxYear}`;
      } else {
        statYears.textContent = '—';
      }
    }
  }

  function renderGuide(visibleItems, filters){
    visibleItems = visibleItems.filter(item => item.href && item.file);
    if (!guideList || !guideCount) return;

    guideList.innerHTML = '';

    if (!paperData.length) {
      guideCount.textContent = 'No PDF files found';
      const li = document.createElement('li');
      li.className = 'reading-guide-empty';
      li.textContent = 'Add entries to _data/reading.yml and upload PDFs to reading/library/.';
      guideList.appendChild(li);
      return;
    }

    if (!hasActiveFilters(filters)) {
      guideCount.textContent = `${fmtCount(visibleItems.length)} PDFs in the library`;
      const li = document.createElement('li');
      li.className = 'reading-guide-empty';
      li.textContent = 'Apply a filter to show a focused PDF directory here.';
      guideList.appendChild(li);
      return;
    }

    guideCount.textContent = `${fmtCount(visibleItems.length)} matching PDF${visibleItems.length === 1 ? '' : 's'}`;

    if (visibleItems.length === 0) {
      const li = document.createElement('li');
      li.className = 'reading-guide-empty';
      li.textContent = 'No PDFs match the current filter combination.';
      guideList.appendChild(li);
      return;
    }

    const shownItems = visibleItems.slice(0, maxGuideItems);

    for (const item of shownItems) {
      const li = document.createElement('li');
      const a = document.createElement('a');
      const meta = document.createElement('span');

      a.textContent = item.file;
      a.href = item.href;
      a.target = '_blank';
      a.rel = 'noopener';

      meta.className = 'reading-guide-meta';
      meta.textContent = makeGuideMeta(item);

      li.appendChild(a);
      if (meta.textContent) li.appendChild(meta);
      guideList.appendChild(li);
    }

    if (visibleItems.length > maxGuideItems) {
      const li = document.createElement('li');
      li.className = 'reading-guide-empty';
      li.textContent = `Showing the first ${fmtCount(maxGuideItems)} of ${fmtCount(visibleItems.length)} matches. Add another filter to narrow the list.`;
      guideList.appendChild(li);
    }
  }

  function renderLibraryOrder(visibleItems){
    if (!libraryTitle || !libraryTitle.parentNode) return;

    let anchor = libraryTitle;

    for (const item of visibleItems) {
      if (!item || !item.el) continue;
      libraryTitle.parentNode.insertBefore(item.el, anchor.nextSibling);
      anchor = item.el;
    }
  }

  function update(){
    const filters = getFilters();
    const visibleItems = getFilteredItems();
    const visibleSet = new Set(visibleItems);

    lastVisibleItems = visibleItems;
    updateStats(visibleItems);
    renderLibraryOrder(visibleItems);

    for (const el of entries) {
      const item = dataByElement.get(el);

      if (!item) {
        el.hidden = paperData.length !== 0;
        continue;
      }

      el.hidden = !visibleSet.has(item);
    }

    if (count) {
      const base = `${fmtCount(visibleItems.length)} / ${fmtCount(paperData.length)} papers shown`;
      count.textContent = hasActiveFilters(filters) ? `${base} · ${readableFilterSummary(filters)}` : base;
    }

    if (empty) {
      empty.style.display = visibleItems.length === 0 ? 'block' : 'none';
    }

    renderGuide(visibleItems, filters);
    updateLetterButtons(filters);
    updateJournalOptions(filters);
    renderActiveFilters(filters);
    refreshGameDeckStatus();
  }

  function getLocalDateStamp(){
    const now = new Date();
    const year = now.getFullYear();
    const month = String(now.getMonth() + 1).padStart(2, '0');
    const day = String(now.getDate()).padStart(2, '0');
    return `${year}-${month}-${day}`;
  }

  function shuffle(items){
    return items
      .map(item => ({ item, randomValue: Math.random() }))
      .sort((a, b) => a.randomValue - b.randomValue)
      .map(obj => obj.item);
  }

  function setActionButtonsEnabled(enabled){
    if (copyBtn) copyBtn.disabled = !enabled;
    if (downloadNamesBtn) downloadNamesBtn.disabled = !enabled;
    if (copyDownloadBtn) copyDownloadBtn.disabled = !enabled;
  }

  function formatSelectedNames(){
    return selectedPDFs
      .map((pdf, index) => `${index + 1}. ${pdf.name}`)
      .join('\n');
  }

  function formatSelectedNamesFile(){
    return [
      `Random PDF Selection Date: ${selectedDate}`,
      `Filter Summary: ${selectedFilterSummary}`,
      '',
      formatSelectedNames()
    ].join('\n');
  }

  function renderRandomList(){
    if (!randomList) return;

    randomList.innerHTML = '';

    if (selectedPDFs.length === 0) {
      randomList.innerHTML = '<li>No PDFs found.</li>';
      return;
    }

    for (const pdf of selectedPDFs) {
      const li = document.createElement('li');
      const a = document.createElement('a');

      a.textContent = pdf.name;
      a.href = pdf.href;
      a.target = '_blank';
      a.rel = 'noopener';

      li.appendChild(a);
      randomList.appendChild(li);
    }
  }

  function pickRandomPDFs(){
    const filters = getFilters();
    const currentItems = lastVisibleItems.length ? lastVisibleItems : paperData.filter(item => itemMatches(item, filters));

    selectedPDFs = shuffle(currentItems.filter(item => item.file && item.href))
      .slice(0, 10)
      .map(item => ({
        name: item.file,
        href: item.href
      }));

    selectedDate = getLocalDateStamp();
    selectedFilterSummary = readableFilterSummary(filters);

    renderRandomList();
    setActionButtonsEnabled(selectedPDFs.length > 0);

    if (randomStatus) {
      randomStatus.textContent = selectedPDFs.length
        ? `Selected ${selectedPDFs.length} PDF name${selectedPDFs.length === 1 ? '' : 's'} from current results on ${selectedDate}.`
        : 'No PDFs were found under the current filters.';
    }
  }

  async function copyText(text){
    try {
      if (navigator.clipboard && window.isSecureContext) {
        await navigator.clipboard.writeText(text);
      } else {
        throw new Error('Clipboard API is unavailable.');
      }
    } catch (err) {
      const temp = document.createElement('textarea');
      temp.value = text;
      temp.setAttribute('readonly', '');
      temp.style.position = 'absolute';
      temp.style.left = '-9999px';
      document.body.appendChild(temp);
      temp.select();
      try {
        if (!document.execCommand('copy')) throw new Error('Clipboard unavailable');
      } finally { temp.remove(); }
    }
  }

  async function copyVisiblePDFNames(){
    const items = (lastVisibleItems.length ? lastVisibleItems : getFilteredItems()).filter(item => item.file && item.href);

    if (!items.length) {
      if (randomStatus) randomStatus.textContent = 'No current PDF names to copy.';
      return;
    }

    const text = items.map((item, index) => `${index + 1}. ${item.file}`).join('\n');
    await copyText(text);

    if (randomStatus) {
      randomStatus.textContent = `Copied ${items.length} current PDF name${items.length === 1 ? '' : 's'} to clipboard.`;
    }
  }

  async function copySelectedNames(showStatus = true){
    if (!selectedPDFs.length) return false;

    await copyText(formatSelectedNames());

    if (showStatus && randomStatus) {
      randomStatus.textContent = `Copied ${selectedPDFs.length} PDF name${selectedPDFs.length === 1 ? '' : 's'} to clipboard. Selection date: ${selectedDate}.`;
    }

    return true;
  }

  function downloadSelectedNames(showStatus = true){
    if (!selectedPDFs.length) return false;

    const fileContent = formatSelectedNamesFile();
    const blob = new Blob([fileContent], { type: 'text/plain;charset=utf-8' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');

    a.href = url;
    a.download = `reading-selection-${selectedDate}.txt`;

    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    URL.revokeObjectURL(url);

    if (showStatus && randomStatus) {
      randomStatus.textContent = `Downloaded selected PDF names as reading-selection-${selectedDate}.txt.`;
    }

    return true;
  }

  async function copyAndDownloadSelectedNames(){
    if (!selectedPDFs.length) return;

    await copySelectedNames(false);
    downloadSelectedNames(false);

    if (randomStatus) {
      randomStatus.textContent = `Copied and downloaded ${selectedPDFs.length} PDF name${selectedPDFs.length === 1 ? '' : 's'} as reading-selection-${selectedDate}.txt.`;
    }
  }


  // Memory practice. Reuse the same paper objects, PDF links and filters as the library.
  const ui = id => document.getElementById('pr' + id);
  const tests = {
    recall: ['Research recall','Write the question, research design and main finding.', 'M5 19h4L20 8l-4-4L5 15v4ZM13 7l4 4M4 22h16'],
    note: ['Note → title','Match a passage to the right paper.', 'M5 3h14v18H5zM8 8h8M8 12h8M8 16h5'],
    gaps: ['Fill in the blanks','Complete an abstract or a reading note from memory.', 'M3 7h18M3 12h4m10 0h4M9 10v5h6v-5M3 18h18'],
    author: ['Authors & year → title','Identify the paper from its citation.', 'M16 8a4 4 0 1 1-8 0 4 4 0 0 1 8 0ZM4 21a8 7 0 0 1 16 0'],
    journal: ['Title → journal & year','Recall where and when a paper appeared.', 'M4 5h16v16H4zM8 3v4m8-4v4M4 10h16m-12 4h2m4 0h2m-8 3h2'],
    flash: ['Flashcards','Say the citation and key result, then check your recall.', 'M3 8h15v12H3zM6 4h15v13M7 12h7m-7 4h4'],
    pdf: ['Title → PDF','Pick the matching file from your library.', 'M6 3h8l5 5v13H6zM14 3v6h5M9 13h7m-7 4h5']
  };
  const statusText = ui('Storage');
  const keys = Object.keys(tests);
  const scopeBtns = Array.from(studyView.querySelectorAll('[data-scope]'));
  const nBtns = Array.from(studyView.querySelectorAll('[data-n]'));
  const fields = ui('Inputs'), actions = ui('Actions'), ref = ui('Reference');
  let mode = 'recall', scope = 'all', limit = '10';
  let pool = [], session = [], missed = [], pos = 0, graded = false;
  let screen = 'Home';
  const storeKey = 'paper-recall.v1/' + location.pathname.replace(/\/+$/, '');
  let records = new Map();
  let canSave = true;

  function localOnly(){
    canSave = false;
    statusText.textContent = 'Browser storage is unavailable. Review history will last until this page closes or reloads.';
  }
  try {
    records = new Map(JSON.parse(localStorage.getItem(storeKey) || '[]'));
  } catch (_) { localOnly(); }

  function node(tag, text, cls){
    const el = document.createElement(tag);
    if (text != null) el.textContent = text;
    if (cls) el.className = cls;
    return el;
  }
  function button(parent, text, onClick, cls){
    const el = node('button', text, cls);
    el.type = 'button';
    el.addEventListener('click', onClick);
    parent.append(el);
    return el;
  }
  const topic = p => p.shortTitle || p.title;
  const note = p => p.desc || p.abstract;
  const textForGaps = p => p.abstract || p.desc;
  const cite = p => [p.authorDisplay, p.year].filter(Boolean).join(' · ');
  const journalYear = p => [p.journal,p.year].filter(Boolean).join(' · ');
  const choiceTest = () => ['note','author','journal','pdf'].includes(mode);
  const selfTest = () => mode === 'recall' || mode === 'flash';
  const keyFor = p => mode + '|' + p.recallId;
  const info = p => records.get(keyFor(p)) || {};
  function record(p, ok){
    const step = ok ? Math.min(5, (Number(info(p).step) || 0) + 1) : 0;
    const due = new Date();
    due.setDate(due.getDate() + [0,1,3,7,14,30][step]);
    due.setHours(0,0,0,0);
    const result = {step, due:due.getTime(), missed:!ok};
    if (!ok && mode === 'gaps') result.positions = p.positions;
    records.set(keyFor(p), result);
    if (canSave) {
      try { localStorage.setItem(storeKey, JSON.stringify(Array.from(records))); }
      catch (_) { localOnly(); }
    }
  }

  // Each prompt hides the source file until the answer is revealed.
  function clue(p){
    if (mode === 'note') return excerpt(note(p), 440);
    if (mode === 'author') return cite(p);
    return topic(p);
  }
  function solution(p){
    if (mode === 'journal') return journalYear(p);
    if (mode === 'pdf') return p.file;
    return topic(p);
  }
  const fillers = new Set('these those their there where which about using based study paper authors results findings evidence shows finds suggest through within across under while between whether effects effect during after first second because also however provide examine further consistent identify sample employ estimates above below'.split(' '));
  function gapWords(text){
    const hits = [];
    for (const match of text.matchAll(/[\p{L}\p{M}]+/gu)){
      if (match[0].length >= 5 && !fillers.has(norm(match[0]))) {
        hits.push({word: match[0], start:match.index, end:match.index + match[0].length});
      }
    }
    return hits;
  }
  const clean = s => norm(s).replace(/[^\p{L}\p{N}]+/gu,' ').trim();
  for (const p of paperData){
    p.recallId = JSON.stringify([norm(p.file),norm(topic(p)),norm(p.year)]);
    p.gaps = gapWords(textForGaps(p));
  }
  function eligible(items){
    const seen = new Set(), unique = [];
    for (const p of items){
      if (!topic(p) || seen.has(p.recallId)) continue;
      if (mode === 'recall' && !note(p)) continue;
      if (mode === 'gaps' && !p.gaps.length) continue;
      if (mode === 'note' && (!note(p) || clean(clue(p)).includes(clean(topic(p))))) continue;
      if (mode === 'author' && (!p.authorDisplay || !p.year)) continue;
      if (mode === 'journal' && (!p.journal || !p.year)) continue;
      if (mode === 'pdf' && !p.file) continue;
      if (mode === 'flash' && !note(p) && !cite(p) && !p.file && !p.journal) continue;
      seen.add(p.recallId);
      unique.push(p);
    }
    if (!choiceTest()) return unique;
    // Skip ambiguous prompts, e.g. two papers by the same authors in one year.
    const answers = new Map();
    for (const p of unique){
      const q = clean(clue(p)), a = norm(solution(p));
      if (!answers.has(q)) answers.set(q, a);
      else if (answers.get(q) !== a) answers.set(q, null);
    }
    return unique.filter(p => answers.get(clean(clue(p))));
  }

  function modePicker(){
    for (const k of keys){
      const [name, description, path] = tests[k];
      const label = node('label'), icon = node('span', null, 'pr-icon');
      const radio = node('input'), words = node('span');
      // Only static, local SVG path literals appear here.
      icon.innerHTML = '<svg width="21" height="21" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linejoin="round" stroke-linecap="round" aria-hidden="true"><path d="'+path+'"/></svg>';
      words.append(node('strong',name), node('span',description,'pr-small'));
      radio.type = 'radio'; radio.name = 'prTest'; radio.value = k;
      radio.checked = k === mode;
      radio.addEventListener('change', () => {
        mode = k;
        scope = 'all';
        refreshGameDeckStatus();
      });
      label.append(icon, words, radio);
      ui('Modes').append(label);
    }
  }

  function subset(deck, which){
    if (which === 'missed') return deck.filter(p => info(p).missed);
    if (which === 'due') return deck.filter(p => info(p).due <= Date.now());
    return deck;
  }
  function refreshGameDeckStatus(){
    if (screen !== 'Home') return;
    const items = getFilteredItems(), filters = getFilters();
    pool = eligible(items);
    const active = subset(pool,scope);
    const size = limit === 'all' ? active.length : Math.min(Number(limit),active.length);
    const choices = choiceTest() ? new Set(pool.map(p => norm(solution(p)))).size : 0;
    const tooFew = choiceTest() && choices < 2;
    const n = items.length;
    ui('Selection').textContent = (hasActiveFilters(filters) ? 'Filtered library' : 'Full library') +
      ' · ' + fmtCount(n) + (n === 1 ? ' paper' : ' papers') +
      (pool.length < n ? ' · ' + pool.length + ' usable for this test' : '');
    for (const radio of ui('Modes').querySelectorAll('input')){
      radio.checked = radio.value === mode;
      radio.closest('label').classList.toggle('pr-on', radio.checked);
    }
    for (const b of scopeBtns){
      b.setAttribute('aria-pressed', String(b.dataset.scope === scope));
      b.querySelector('b').textContent = fmtCount(subset(pool,b.dataset.scope).length);
    }
    for (const b of nBtns) b.setAttribute('aria-pressed', String(b.dataset.n === limit));
    ui('Start').disabled = size === 0 || tooFew;
    ui('Start').textContent = size && !tooFew ? 'Start ' + size + (size === 1 ? ' question' : ' questions') + '  →' : 'Start practice';
    let help = 'Missed papers are due now. Correct answers return in 1, 3, 7, 14 or 30 days.';
    if (!n) help = paperData.length ? 'No papers match. Change or clear the library filters.' : 'Add papers to your reading data to start practising.';
    else if (!pool.length) help = ({
      recall:'This test needs a title and a note or abstract. Try Flashcards instead.',
      gaps:'No suitable words in these notes or abstracts. Try another test.',
      note:'Choose notes with a unique passage that does not contain the title.',
      author:'Choose papers with authors, a year and an unambiguous citation.',
      journal:'Choose papers with both a journal and a year.',
      flash:'These papers need titles and some reference information.',
      pdf:'No matching PDFs. Choose another test or change the filters.'
    })[mode];
    else if (tooFew) help = 'This test needs two distinct answers. Broaden the filters or try Flashcards.';
    else if (!size) help = scope === 'missed' ? 'No missed papers for this test. Choose All papers.' : 'Nothing is due for this test. Choose All papers.';
    ui('Hint').textContent = help;
  }

  function showScreen(next){
    screen = next;
    for (const name of ['Home','Run','Result']) ui(name).hidden = name !== next;
    backToLibraryBtn.hidden = next === 'Run';
    ui('Exit').hidden = next !== 'Run';
    if (next === 'Home') refreshGameDeckStatus();
  }
  function focusTitle(id){
    ui(id).focus({preventScroll:true});
    studyView.scrollIntoView({block:'start',behavior:'instant'});
  }
  function home(){
    session = []; missed = []; pos = 0;
    fields.replaceChildren();
    ref.replaceChildren();
    actions.replaceChildren();
    ui('Review').replaceChildren();
    ui('Retry').replaceChildren();
    showScreen('Home');
    focusTitle('Welcome');
  }

  function addPDF(parent,p){
    if (!p.href || !p.file) return;
    const link = node('a', 'Open PDF · ' + p.file);
    link.href = p.href; link.target = '_blank'; link.rel = 'noopener noreferrer';
    parent.append(link);
  }
  function showAnswer(p){
    ref.replaceChildren(node('strong',topic(p)));
    const details = [p.authorDisplay,p.journal,p.year].filter(Boolean).join(' · ');
    if (details) ref.append(node('p',details,'pr-small'));
    for (const [heading,text] of [['Reading note',p.desc],['Abstract',p.abstract]]){
      if (!text || (heading === 'Abstract' && text === p.desc)) continue;
      ref.append(node('h3',heading),node('p',text));
    }
    addPDF(ref,p);
    ref.hidden = false;
  }
  function progress(){
    const done = pos + (graded ? 1 : 0);
    ui('Bar').max = session.length; ui('Bar').value = done;
    ui('Progress').textContent = (pos+1) + ' / ' + session.length + '  ·  ' + (done-missed.length) + (selfTest() ? ' recalled' : ' correct');
  }
  function response(msg, wrong){
    ui('Response').textContent = msg;
    ui('Response').classList.toggle('pr-wrong', Boolean(wrong));
  }
  function grade(ok,feedback){
    if (graded || screen !== 'Run') return;
    graded = true;
    const p = session[pos];
    if (!ok) missed.push(p);
    record(p,ok);
    progress();
    if (ref.hidden) showAnswer(p);
    response(feedback + (ok ? '' : ' Added to Missed.'), !ok);
    actions.replaceChildren();
    const last = pos+1 === session.length;
    button(actions, last ? 'See results' : 'Next paper  →', () => {
      if (!graded) return;
      if (last) finish();
      else { pos++; question(); }
    }, 'pr-primary');
    ui('Response').scrollIntoView({block:'nearest',behavior:'instant'});
  }

  function freeRecall(p){
    if (mode === 'recall'){
      for (const [title,hint] of [
        ['Research question','What are the authors trying to explain?'],
        ['Research design','What data, comparison, identifying assumption or model do they use?'],
        ['Main finding','What do they find? Include the sign or magnitude if you can.']
      ]){
        const label = node('label',title);
        const box = node('textarea');
        box.placeholder = hint; box.rows = 2; box.autocomplete = 'off';
        label.append(box); fields.append(label);
      }
    }
    button(actions,'Reveal answer', () => {
      fields.querySelectorAll('textarea').forEach(el => el.readOnly = true);
      response(mode === 'recall' ? 'Compare your answer with the reference. How much could you recall?' : 'Did you recall the citation and main result?');
      showAnswer(p);
      actions.replaceChildren();
      button(actions,'Review again',() => grade(false,'Marked for review.'),'pr-wrong');
      button(actions,'I remembered',() => grade(true,'Marked as recalled.'),'pr-primary');
      ui('Response').scrollIntoView({block:'nearest',behavior:'instant'});
    },'pr-primary');
  }
  function options(p){
    const answer = solution(p);
    const dis = new Map();
    for (const other of shuffle(pool)){
      const value = solution(other);
      if (norm(value) !== norm(answer)) dis.set(norm(value),value);
      if (dis.size === 3) break;
    }
    const values = shuffle([answer,...dis.values()]);
    for (const [i,value] of values.entries()){
      const b = button(fields,'', () => {
        if (graded) return;
        for (const [j,el] of Array.from(fields.children).entries()){
          el.disabled = true;
          if (values[j] === answer) el.classList.add('pr-right');
          else if (j === i) el.classList.add('pr-wrong');
        }
        grade(value === answer, value === answer ? 'Correct.' : 'Correct answer — ' + answer + '.');
      });
      b.append(node('b','ABCD'[i]),node('span',value));
    }
  }

  function completeText(p){
    const text = textForGaps(p);
    // Retry missed words at their original positions, without saving answer text.
    const saved = info(p).positions;
    const blanks = Array.isArray(saved) ? p.gaps.filter(hit => saved.includes(hit.start)).slice(0,3) : [];
    if (!blanks.length){
      for (const hit of shuffle(p.gaps)){
        if (blanks.every(b => norm(b.word) !== norm(hit.word) && Math.abs(b.start - hit.start) >= 22)) blanks.push(hit);
        if (blanks.length === 3) break;
      }
    }
    blanks.sort((a,b) => a.start - b.start);
    p.positions = blanks.map(hit => hit.start);
    let from = 0;
    const passage = node('p',null,'pr-passage');
    const boxes = blanks.map((hit,i) => {
      const box = node('input',null,'pr-gap');
      box.setAttribute('aria-label','Missing word ' + (i+1));
      box.setAttribute('autocapitalize','off');
      box.spellcheck = false; box.autocomplete = 'off';
      box.placeholder = '('+(i+1)+')';
      passage.append(text.slice(from,hit.start),box);
      from = hit.end;
      return box;
    });
    passage.append(text.slice(from));
    fields.append(passage);
    button(actions,'Check words',() => {
      let correct = 0;
      for (const [i,box] of boxes.entries()){
        const right = clean(box.value) === clean(blanks[i].word);
        box.readOnly = true;
        box.classList.add(right ? 'pr-right' : 'pr-wrong');
        if (right) correct++;
      }
      const answers = blanks.map((h,i) => '('+(i+1)+') '+h.word).join('  ·  ');
      grade(correct === blanks.length,correct + '/' + blanks.length + ' words correct. ' + answers + '.');
    },'pr-primary');
  }

  function question(){
    const p = session[pos];
    graded = false;
    progress();
    actions.replaceChildren(); fields.replaceChildren(); ref.replaceChildren();
    ref.hidden = true; response('');
    ui('Prompt').textContent = ({
      recall:'Recall the paper without your notes', note: p.desc ? 'Which paper matches this reading note?' : 'Which paper matches this abstract?',
      gaps:(p.abstract ? 'Abstract' : 'Reading note') + ' · Fill in the missing words',
      author:'Which paper did they write?',journal:'Which journal and year?',pdf:'Which file belongs to this paper?',
      flash:'Recall the authors, year and main finding'
    })[mode];
    ui('Question').textContent = clue(p);
    ui('Question').classList.toggle('pr-note',mode === 'note');
    if (selfTest()) freeRecall(p);
    else if (mode === 'gaps') completeText(p);
    else options(p);
    focusTitle('Question');
  }

  function start(deck){
    if (!deck.length) return;
    session = shuffle(deck);
    missed = []; pos = 0;
    ui('RunMode').textContent = tests[mode][0];
    showScreen('Run');
    question();
  }

  function finish(){
    const total = session.length, correct = total - missed.length;
    const retry = ui('Retry'), list = ui('Review');
    fields.replaceChildren(); actions.replaceChildren(); ref.replaceChildren();
    retry.replaceChildren(); list.replaceChildren();
    ui('ResultLabel').textContent = tests[mode][0] + (selfTest() ? ' · Self-assessment' : ' · Results');
    ui('Score').textContent = correct + ' / ' + total + (selfTest() ? ' recalled' : ' correct') + '  ·  ' + Math.round(100*correct/total) + '%';
    ui('Summary').textContent = missed.length ? missed.length + (missed.length === 1 ? ' paper needs' : ' papers need') + ' another look.' : 'All clear. Your next review is scheduled.';
    if (missed.length){
      button(retry,'Retry missed ('+missed.length+')',()=>start(missed.slice()),'pr-primary');
      button(retry,'Copy missed list', async e => {
        const b = e.currentTarget;
        try {
          await copyText(missed.map(p => p.file || topic(p)).join('\n'));
          b.textContent = 'Copied';
        } catch (_) { b.textContent = 'Copy unavailable'; }
      });
      for (const p of missed){
        const li = node('li',topic(p));
        if (p.file) { li.append(node('br')); addPDF(li,p); }
        list.append(li);
      }
    }
    button(retry,'New session',home,missed.length ? '' : 'pr-primary');
    showScreen('Result');
    focusTitle('Score');
  }

  function route(initial){
    const hash = location.hash;
    const library = ['#library','#readingFilters','#readingLibraryView'].includes(hash);
    libraryView.hidden = !library;
    studyView.hidden = library;
    if (library && screen !== 'Home') home();
    if (!library) refreshGameDeckStatus();
    if (library) {
      const target = document.getElementById(hash.slice(1));
      if (target) target.scrollIntoView({block:'start',behavior:'instant'});
    } else if (!initial) {
      focusTitle('Welcome');
    }
  }

  function setupPractice(){
    modePicker();
    for (const b of scopeBtns) b.addEventListener('click', () => {
      scope = b.dataset.scope; refreshGameDeckStatus();
    });
    for (const b of nBtns) b.addEventListener('click', () => {
      limit = b.dataset.n; refreshGameDeckStatus();
    });
    ui('Start').addEventListener('click',() => {
      refreshGameDeckStatus();
      if (ui('Start').disabled) return;
      const deck = subset(pool,scope);
      start(shuffle(deck).slice(0,limit === 'all' ? deck.length : Number(limit)));
    });
    ui('Exit').addEventListener('click',() => {
      if (!graded && Array.from(fields.querySelectorAll('textarea,input')).some(el => el.value.trim()) &&
          !window.confirm('End this session and discard your ungraded answer?')) return;
      home();
    });
    window.addEventListener('hashchange',() => route(false));
    window.addEventListener('pageshow',() => { if (screen === 'Home') refreshGameDeckStatus(); });
    document.addEventListener('visibilitychange',() => { if (!document.hidden && screen === 'Home') refreshGameDeckStatus(); });
  }


  input.addEventListener('input', update);
  input.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') {
      input.value = '';
      update();
    }
  });

  if (initialInput) {
    initialInput.addEventListener('input', () => {
      selectedInitials = parseInitialSet(initialInput.value);
      update();
    });
    initialInput.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') {
        selectedInitials.clear();
        syncInitialInput();
        update();
      }
    });
  }

  if (yearInput) {
    yearInput.addEventListener('input', update);
    yearInput.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') {
        yearInput.value = '';
        update();
      }
    });
  }

  if (journalAll) {
    journalAll.addEventListener('change', () => {
      selectedJournals.clear();
      update();
    });
  }

  if (journalDetails) {
    document.addEventListener('click', (event) => {
      if (journalDetails.open && !journalDetails.contains(event.target)) {
        journalDetails.open = false;
      }
    });
  }

  if (resetFiltersBtn) {
    resetFiltersBtn.addEventListener('click', () => {
      input.value = '';
      selectedInitials.clear();
      selectedJournals.clear();
      if (initialInput) initialInput.value = '';
      if (yearInput) yearInput.value = '';
      update();
      input.focus();
    });
  }

  if (sortSelect) sortSelect.addEventListener('change', update);
  if (compactToggle) {
    compactToggle.addEventListener('click', () => {
      compactMode = !compactMode;
      const page = document.getElementById('readingPage');
      if (page) page.classList.toggle('is-compact', compactMode);
      compactToggle.classList.toggle('is-active', compactMode);
      compactToggle.setAttribute('aria-pressed', compactMode ? 'true' : 'false');
      compactToggle.textContent = compactMode ? 'Comfortable cards' : 'Compact cards';
    });
  }
  if (copyVisibleBtn) copyVisibleBtn.addEventListener('click', copyVisiblePDFNames);

  if (randomBtn) randomBtn.addEventListener('click', pickRandomPDFs);
  if (copyBtn) copyBtn.addEventListener('click', () => copySelectedNames(true));
  if (downloadNamesBtn) downloadNamesBtn.addEventListener('click', () => downloadSelectedNames(true));
  if (copyDownloadBtn) copyDownloadBtn.addEventListener('click', copyAndDownloadSelectedNames);

  setupPractice();
  hydrateCardMeta();
  buildLetterButtons();
  buildYearOptions();
  buildJournalOptions();
  setActionButtonsEnabled(false);
  update();
  route(true);
})();
</script>
