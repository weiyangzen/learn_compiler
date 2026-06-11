# Research: sources/bpf-next/tools/lib/python/kdoc/latex_fonts.py

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/python/kdoc/latex_fonts.py`
Purpose: diagnostic helper for `make pdfdocs` failures caused by XeTeX seeing Noto CJK variable fonts. Important symbols: `LatexFontChecker`, `get_noto_cjk_vf_fonts()` invoking `fc-list`, `self.re_cjk` for filtering relevant families, and `check()` for producing a user-facing remediation message. Dependencies/integration: uses `fontconfig`/`fc-list`, environment override `FONTS_CONF_DENY_VF`, and is intended for documentation-build error handling rather than normal parsing. Risks/study notes: behavior depends on host fontconfig output format and external binaries; `rel_file` is computed in `check()` but not used.
