# Research: sources/bpf-next/fs/verity/Kconfig

Source group: `group-003682-34429301e140`
Grouped report: `Docs/researches/groups/group-003682-34429301e140_research.md`

## `sources/bpf-next/fs/verity/Kconfig`
Purpose: Kconfig for fs-verity and optional builtin signature verification.

- Important configuration: `FS_VERITY` depends on `PAGE_SHIFT <= 16` and selects hash-library support; `FS_VERITY_BUILTIN_SIGNATURES` depends on `FS_VERITY` and selects `SYSTEM_DATA_VERIFICATION`.
- Dependencies: assumptions about pagecache layout require page size <= 64K; builtin signatures rely on the kernel’s PKCS#7/X.509 verification stack.
- Integration role: controls whether the fs-verity core and optional signature enforcement code are built.
- Risks: enabling builtin signatures brings policy and trust-store complexity explicitly warned about in help text.
- Study notes: the Kconfig help is important context for later code comments: fs-verity is primarily integrity, not full authenticity, unless combined with external trust decisions.
