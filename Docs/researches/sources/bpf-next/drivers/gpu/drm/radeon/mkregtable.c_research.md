# Research: sources/bpf-next/drivers/gpu/drm/radeon/mkregtable.c

Source group: `group-001779-ef5886337198`
Grouped report: `Docs/researches/groups/group-001779-ef5886337198_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/mkregtable.c`
- Purpose: standalone userspace utility that parses an authorization file and emits a C bitmap table of “safe” registers for Radeon register checking.
- Important symbols/configuration: inlined Linux-style `list_head` helpers; `struct offset` and `struct table`; `parser_auth()` reads a simple text format where the first line provides GPU prefix and last register, then later lines contribute hex offsets; `table_build()` allocates the bitmap and flips bits for listed offsets; `table_print()` emits `static const unsigned <gpu>_reg_safe_bm[...]`.
- Dependencies/integration: uses libc, POSIX file APIs, and regex parsing. Output is intended to be compiled back into driver-side register-validation code; this tool is part of the build/tooling chain rather than kernel runtime.
- Risks: duplicate offsets toggle the bitmap bit twice because `table_build()` uses XOR, so malformed input can silently re-mark a register as unsafe. Input parsing is brittle: regex is permissive, there is little validation, and many allocations/files are not cleaned up because the tool is short-lived. `gpu_name`/`last_reg_s` are fixed-width and may truncate unexpected inputs.
- Study notes: the bitmap is inverted from the usual allowlist intuition: it is initialized to all `1`s and listed offsets are flipped to `0`. Understanding that makes the generated tables easier to interpret.
