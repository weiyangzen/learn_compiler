# Research: sources/elfutils/libasm/asm_newscngrp.c

Source group: `group-004708-830f1d6bb1f6`
Grouped report: `Docs/researches/groups/group-004708-830f1d6bb1f6_research.md`

## `sources/elfutils/libasm/asm_newscngrp.c`
Purpose: creates a new ELF section group descriptor. Important symbols: `asm_newscngrp`, `grpname` string-table entry, group ring insertion into `ctx->groups`. Dependencies: `libasmP.h`, `system.h`, `elf_newscn`, `dwelf_strtab`. Integration role: manages COMDAT/group metadata that `asm_end` later serializes as `SHT_GROUP`. Risks/study notes: text mode is explicitly unimplemented and calls `abort()`; there is no visible locking around context mutation here, unlike many other libasm APIs.
