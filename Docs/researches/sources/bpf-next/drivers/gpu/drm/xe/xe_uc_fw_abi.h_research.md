# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_uc_fw_abi.h

Source group: `group-001844-5c33058954d8`
Grouped report: `Docs/researches/groups/group-001844-5c33058954d8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_uc_fw_abi.h`
- Purpose: ABI/layout definitions and in-source documentation for supported firmware container formats: CSS-based, GSC/CPD-based, and late-binding/FPT-based binaries.
- Important symbols: CSS structs (`uc_css_header`, `uc_css_rsa_info`, `uc_css_guc_info`), GSC structs (`gsc_layout_pointers`, `gsc_bpdt_header`, `gsc_bpdt_entry`, `gsc_cpd_header_v2`, `gsc_cpd_entry`, `gsc_manifest_header`), and late-binding structs (`csc_fpt_header`, `csc_fpt_entry`), with many bitfield macros and a `static_assert(sizeof(struct uc_css_header) == 128)`.
- Dependencies/integration: parsed directly by `xe_uc_fw.c`; this header is both documentation and binary contract for firmware metadata extraction.
- Risks/study notes: structures are `__packed`, so consumers must avoid alignment assumptions. The extensive DOC blocks are the main study aid for understanding why the parser walks header chains in a particular order.
