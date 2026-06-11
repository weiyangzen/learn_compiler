# Research: sources/bpf-next/fs/binfmt_flat.c

Source group: `group-003528-9e763b4e4419`
Grouped report: `Docs/researches/groups/group-003528-9e763b4e4419_research.md`

## `sources/bpf-next/fs/binfmt_flat.c`
- Purpose: loader for `bFLT` flat executables, mainly NOMMU-oriented, with optional gzip-compressed payload support (`CONFIG_BINFMT_ZFLAT`) and legacy relocation format support (`CONFIG_BINFMT_FLAT_OLD`).
- Key flow: `load_flat_binary()` sizes the initial stack, calls `load_flat_file()`, updates per-library data pointers, installs arg/env tables with `create_flat_tables()`, and starts execution. `load_flat_file()` parses `struct flat_hdr`, enforces version/size/resource checks, creates mappings, reads or inflates text/data, applies GOT and relocation fixups (`calc_reloc`, `flat_get_addr_from_rp`, `flat_put_addr_at_rp`, `old_reloc`), flushes icache, and zeroes bss/brk/stack space.
- Integration/risk notes: depends on `linux/flat.h`, arch hooks in `asm/flat.h`, `read_code()`, `vm_mmap()`, and NOMMU/MMU branches; `MAX_SHARED_LIBS` is effectively 1 here. Main fragility is relocation correctness and endian/version handling, plus compressed-image paths that copy between kernel/user buffers and rely on header fields staying sane.
