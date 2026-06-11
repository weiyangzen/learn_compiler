# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_msg_x86.h

Source group: `group-001828-5f073c9eec93`
Grouped report: `Docs/researches/groups/group-001828-5f073c9eec93_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_msg_x86.h`
- Purpose: minimal x86/x86_64 shim that imports VMware backdoor helpers from `asm/vmware.h`.
- Important symbols: no local logic; inclusion itself selects the x86 hypercall implementation.
- Dependencies/integration: paired with `vmwgfx_msg_arm64.h`; `vmwgfx_msg.c` includes both and relies on the architecture preprocessor guards.
- Risks/study notes: almost all behavior is outside this file, so real study target on x86 is the kernel’s `asm/vmware.h` API contract.
