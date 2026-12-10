---
layout: default
title: Veille bibliothèques et médiathèques
---
<div class="wrap">

  <header class="site">
    <p class="kicker">Eurométropole de Strasbourg · Service Expérimentation Innovation</p>
    <h1>Veille bibliothèques <span class="dot">&</span> médiathèques</h1>
    <div class="meta">
      <span class="pill">📅 Mise à jour quotidienne à 07h00 (Europe/Paris)</span>
      <span class="pill">🧪 Période d'essai</span>
    </div>
  </header>

  <div class="notice">📬 <b>Cette page est mise à jour automatiquement</b> par la tâche planifiée de veille : chaque édition y est publiée dès 07h00, sans action manuelle. Chaque information est sourcée et datée ; les synthèses de sources étrangères sont traduites en français.</div>

  <section class="theme" id="editions">
    <div class="theme-head"><div class="bar"></div><div class="ico">🗞️</div><h2>Éditions publiées <div class="hint">les plus récentes en premier</div></h2></div>
    <div class="theme-body">
      <div class="post-list">
      {% assign sorted = site.posts | sort: 'date' | reverse %}
      {% for post in sorted %}
        <article class="card">
          <div class="top"><span class="chip type-actu">Édition n°{{ post.edition }}</span><span class="chip date">{{ post.date | date: "%d/%m/%Y" }}</span></div>
          <h3><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
          <p>{{ post.excerpt | strip_html | truncate: 220 }}</p>
          <div class="tags">{% for tag in post.tags %}<span class="tag">{{ tag }}</span>{% endfor %}</div>
        </article>
      {% endfor %}
      </div>
    </div>
  </section>

  <footer>
    <p class="wordmark">Veille bibliothèques <span class="dot">&</span> médiathèques</p>
    <p>Service Expérimentation Innovation · Eurométropole de Strasbourg · Site publié automatiquement, sans intervention manuelle.</p>
  </footer>

</div>
