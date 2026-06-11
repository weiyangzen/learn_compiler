# Research: sources/bpf-next/drivers/media/platform/mediatek/vpu/mtk_vpu.h

Source group: `group-002191-cf99e61c89bf`
Grouped report: `Docs/researches/groups/group-002191-cf99e61c89bf_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vpu/mtk_vpu.h`
Public header for the MediaTek VPU kernel-side API. It defines the IPI callback type `ipi_handler_t`, IPI routing IDs in `enum ipi_id`, watchdog reset registration IDs in `enum rst_id`, and the exported control/query entry points such as `vpu_ipi_register()`, `vpu_ipi_send()`, `vpu_load_firmware()`, and capability/memory helpers. The only direct dependency shown is `struct platform_device` from `<linux/platform_device.h>`, so this file is an interface layer rather than implementation. Integration role: other MediaTek media blocks use this header to find the shared VPU device, exchange mailbox-style messages, register watchdog recovery hooks, and map VPU data memory into kernel VA space. Risks/study notes: all semantics are contract-only here, so correctness depends on unseen implementations; note the API promises thread-safe send and interrupt-context handler execution, which matters for lock design and callback constraints.
