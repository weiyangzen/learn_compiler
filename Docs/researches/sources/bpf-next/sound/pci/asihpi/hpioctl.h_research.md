# Research: sources/bpf-next/sound/pci/asihpi/hpioctl.h

Source group: `group-004237-8299717f6dc6`
Grouped report: `Docs/researches/groups/group-004237-8299717f6dc6_research.md`

## `sources/bpf-next/sound/pci/asihpi/hpioctl.h`
- Purpose: declarations for ioctl-facing HPI driver entry points and the kernel-owner sentinel.
- Important symbols: `asihpi_adapter_probe/remove`, `asihpi_init/exit`, `asihpi_hpi_release`, `asihpi_hpi_ioctl`, `hpi_send_recv`, and `HOWNER_KERNEL`.
- Dependencies/integration: shared by HPI wrappers that need a kernel-context send/receive path and by module registration code.
- Risks: `HOWNER_KERNEL` is a raw sentinel pointer value, so ownership comparisons are convention-based.
- Study notes: use this as the boundary between generic HPI wrappers and Linux file/device plumbing.
