# Changelog

## 0.2.0 (unreleased)

- Live writes: `live: true` passed when the user asked for the change or agreed to it, never for
  one they did not ask for, as Unblock now words it; publishing with `live: true` on the user's
  request; the brief's confirmation covers the live writes of its setup.
- Fewer stops: the brief asks its confirmation and every open choice (SEO plugin, imagery,
  references) in one question call, and the design system goes on to the first page without
  waiting.
- SEO plugins: SureRank, The SEO Framework and Slim SEO join the four others. The brief offers them
  with what each lets the agent do (SureRank's abilities once its MCP is on, none for The SEO
  Framework, Slim SEO's meta tags abilities). The SEO title and meta description are written with
  `unblock/update-seo` the same way with the seven, and the SEO audit never takes SureRank's keyword
  check of an Unblock page.
- Components (synced patterns with props and slots): the sitemap lists as candidates the parts that
  come back on several pages or several times on one, accepted with the brief; a page creates the
  accepted ones first, then places them by their embed in its one write; a text changed on one
  page goes through the component's values or slots, its pattern only when the user wants every
  page changed; a list of posts stays a loop; a class written by an expression loads with
  `scope:global`; the code audit flags such a part copied by hand, and allows `include` again; a
  prompt turns a section into a component.
- "Component" now means only these patterns: the audits name a section by its `data-unbk-name`.
- The header and the footer get a link to a page once that page is published, and the brief's
  confirmation never covers publishing a page.
- Unblock 1.1 or later.

## 0.1.0 (2026-10-30)

- First skills: `unblock-site-brief`, `unblock-design-system`, `unblock-build-page`,
  `unblock-content`, `unblock-dynamic-data`, `unblock-audit-accessibility`,
  `unblock-audit-performance`, `unblock-audit-seo`, `unblock-audit-code`.
- Planning kit templates, in `skills/unblock-site-brief/assets/`.
- Pre-launch checklist.
- Prompts library, 21 prompts in seven jobs.
- The content model: post types, taxonomies and field groups made through the site's field plugin,
  with the Unblock tools for ACF and Pods, Meta Box's own abilities, JetEngine's MCP server or the
  user; plugins the owner approved installed with `unblock/install-plugin`, ACF proposed on a site
  with none.
- SEO plugins: the brief lets the owner choose Yoast SEO, Rank Math, SEOPress, All in One SEO or none,
  with what each lets the agent do and the step the owner takes (Rank Math's setup wizard, SEOPress's
  abilities for social texts); the SEO title and meta description read and written with
  `unblock/get-seo` and `unblock/update-seo`, the same way with the four; the SEO audit reads them,
  never the plugins' analysis of an Unblock page.
- Design sessions: three stops for the user (the brief, the art direction picked on three directions
  rendered on a draft, the draft of the first page), the rest decided with the defaults and said;
  temporary photos chosen once for the site, kept by every direction; the page composed in one pass
  and reviewed in its code before writing, looked at once when a browser tool is connected, critiqued
  by a fresh subagent on request; the theme's global styles aligned on a new site.
