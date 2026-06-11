# Research: sources/bpf-next/arch/sparc/lib/NGmemcpy.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/NGmemcpy.S`
Niagara memcpy template using register windows (`save/restore`), twin 16-byte block loads, and cache-initializing stores. Key pieces are `RESTORE_ASI`, `LOAD_TWIN`, inline exception return helpers under `#ifndef EX_RETVAL`, and the large block-copy path that aligns destination to 64 bytes and then chooses among 16-byte-aligned, 8-byte-aligned, or shift/mask cases before a byte tail. Dependencies include `asm/asi.h`, `asm/thread_info.h`, and wrapper macros; integration role is the base for `NGcopy_*` and runtime patching. Risks: complex alignment mixing, manual ASI management, and no overlap handling.
