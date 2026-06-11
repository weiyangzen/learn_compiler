# Research: sources/bpf-next/arch/x86/boot/compressed/tdx.h

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/compressed/tdx.h`
Header exposing `early_tdx_detect()` only when `CONFIG_INTEL_TDX_GUEST` is enabled, else a stub. It is a minimal feature gate for compressed boot code.
