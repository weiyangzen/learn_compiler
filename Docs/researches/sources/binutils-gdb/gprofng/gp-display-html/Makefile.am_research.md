# Research: sources/binutils-gdb/gprofng/gp-display-html/Makefile.am

Source group: `group-000458-969f23c9a025`
Grouped report: `Docs/researches/groups/group-000458-969f23c9a025_research.md`

## `sources/binutils-gdb/gprofng/gp-display-html/Makefile.am`
Purpose: Automake source for generating and installing the `gprofng-display-html` script from a template.

Important symbols/configuration:
- `bin_SCRIPTS = gprofng-display-html` installs the generated script into `bindir`.
- `do_subst = sed -e 's/BINUTILS_VERSION/$(VERSION)/'` injects package version text.
- Build rule transforms `gp-display-html.in` into an executable script and marks it executable.

Dependencies:
- Automake, `sed`, `chmod`.
- `VERSION` supplied by configure-time substitution.

Integration role:
- Lightweight packaging layer for an HTML display helper in the `gprofng` toolset.
- Keeps the generated script version-synchronized with the enclosing package.

Risks:
- Only substitutes one token; if the template expects more configure-time data, this file will not provide it.
- `CLEANFILES` removes the generated script, so any local edits to the generated artifact are ephemeral.

Study notes:
- Minimal example of script generation inside the subtree.
- Useful contrast with compiled components: this path is pure template substitution, not compilation.
