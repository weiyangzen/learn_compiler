# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_msg_arm64.h

Source group: `group-001828-5f073c9eec93`
Grouped report: `Docs/researches/groups/group-001828-5f073c9eec93_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_msg_arm64.h`
- Purpose: arm64 implementation of VMware backdoor hypercalls by encoding x86-style I/O semantics into ARM register conventions.
- Important symbols/configuration: port constants `0x5658/0x5659`, magic `0x564D5868`, and synthetic `x7` bitfields (`X86_IO_*`) emulate x86 I/O width/direction/string flags.
- Exposed API: `vmware_hypercall1/5/6/7()` for standard backdoor calls and `vmware_hypercall_hb_{out,in}()` for high-bandwidth transfers.
- Dependencies/integration: only compiled on `__aarch64__`; used by `vmwgfx_msg.c` as a drop-in replacement for x86 `asm/vmware.h` helpers.
- Risks/study notes: interface is extremely ABI-sensitive; outputs are returned through specific registers and `asm_inline volatile("mrs xzr, mdccsr_el0;")` is the actual hypercall trigger, so any calling-convention mismatch breaks host communication.
