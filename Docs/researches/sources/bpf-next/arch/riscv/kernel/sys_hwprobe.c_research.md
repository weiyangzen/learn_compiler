# Research: sources/bpf-next/arch/riscv/kernel/sys_hwprobe.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/sys_hwprobe.c`
Implements the `riscv_hwprobe` syscall and its VDSO data-precompute backend. It exposes homogeneous CPU capabilities, performance characteristics, block sizes, timebase frequency, address-space limits, and vendor extension bitmaps.

Capability synthesis is split across helpers like `hwprobe_arch_id()`, `hwprobe_isa_ext0()`, `hwprobe_isa_ext1()`, `hwprobe_misaligned()`, `hwprobe_vec_misaligned()`, and vendor-specific `hwprobe_isa_vendor_ext_*`. The common rule is intersection across the requested CPU mask: a feature is only reported if no CPU in the mask is missing it. `hwprobe_get_values()` handles value queries; `hwprobe_get_cpus()` filters a caller-supplied mask down to CPUs satisfying all requested key/value pairs.

Under MMU builds, the file precomputes “all CPUs” answers into `vdso_k_arch_data` via `complete_hwprobe_vdso_data()`, synchronized with `pending_boot_probes` and `boot_probes_done`. Risks are ABI evolution and mask semantics: unknown keys are intentionally downgraded to `key = -1`, not treated as fatal.
