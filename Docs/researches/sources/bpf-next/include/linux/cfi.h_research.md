# Research: sources/bpf-next/include/linux/cfi.h

Source group: `group-003748-f9c6bba53dea`
Grouped report: `Docs/researches/groups/group-003748-f9c6bba53dea_research.md`

## `sources/bpf-next/include/linux/cfi.h`
Purpose: kernel-facing Clang CFI support API, exposing failure reporting, function-hash extraction, BPF type hashes, optional trap detection, and module finalization hooks gated by config. Dependencies include `asm/cfi.h` and module/bug infrastructure; integration is security-hardening and BPF/module runtime validation, with study notes around `CONFIG_CFI` / `CONFIG_ARCH_USES_CFI_TRAPS` / `CONFIG_MODULES` feature gates and the default 4-byte prefix assumption in `cfi_get_offset`.
