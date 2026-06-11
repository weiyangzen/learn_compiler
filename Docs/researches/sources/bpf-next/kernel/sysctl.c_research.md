# Research: sources/bpf-next/kernel/sysctl.c

Source group: `group-003937-694e773e6866`
Grouped report: `Docs/researches/groups/group-003937-694e773e6866_research.md`

## `sources/bpf-next/kernel/sysctl.c`
- Purpose: core `/proc/sys` handler implementations for strings, ints, uints, bools, long vectors, bitmaps, static keys, and base kernel sysctl registration.
- Important symbols/configuration: `sysctl_vals[]`, `sysctl_long_vals[]`; `enum sysctl_writes_mode` and `sysctl_writes_strict`; parser helpers (`proc_get_long`, `proc_put_long`, `strtoul_lenient`); public handlers `proc_dostring`, `proc_dointvec`, `proc_douintvec`, `proc_dobool`, `proc_doulongvec_minmax`, `proc_do_large_bitmap`, `proc_do_static_key`; `sysctl_subsys_table`.
- Dependencies/config: most functionality gated by `CONFIG_PROC_SYSCTL`; fallback stubs return `-ENOSYS` otherwise. Uses proc/sysctl framework, capability checks, bitmap helpers, static keys, and exported constant bounds like `SYSCTL_ZERO/ONE`.
- Integration role: this is the reusable parser/conversion layer behind many kernel sysctl nodes, including entries registered here and elsewhere (for example `overflowuid` in `sys.c`).
- Risks: write semantics depend on global `kernel.sysctl_writes_strict`; numeric handlers reject/ignore nonzero file positions differently by mode; array support is intentionally absent for unsigned/bool helpers; parser tolerates trailing characters only through explicit permitted trailers.
- Study notes: the design separates text parsing from typed conversion/range enforcement; `proc_do_large_bitmap()` is notable for partial-write handling across truncated buffers.
