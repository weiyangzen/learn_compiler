# Research: sources/bpf-next/drivers/media/platform/qcom/venus/hfi_venus.c

Source group: `group-002200-c5824089c99e`
Grouped report: `Docs/researches/groups/group-002200-c5824089c99e_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_venus.c`
- Purpose: core HFI transport implementation for queue setup, DMA-backed shared memory, firmware boot/shutdown, command submission, interrupt handling, and session/core operations exposed through `struct hfi_ops`.
- Important symbols: queue metadata structs, `venus_hfi_device`, queue helpers `venus_write_queue()`/`venus_read_queue()`, power/boot helpers `venus_run()`, `venus_power_on/off()`, ISR pair `venus_isr()`/`venus_isr_thread()`, session command wrappers, suspend/resume logic, and exported `venus_hfi_create()/destroy()/queues_reinit()`.
- Dependencies: heavy interaction with `core.h`, HFI command/message helpers, register definitions from `hfi_venus_io.h`, firmware/resource tables, DMA API, IRQ/threading primitives, completions, and many platform-version macros.
- Integration role: this is the transport spine between Linux and the Venus firmware. Higher layers build packets via helper functions, this file places them on shared queues, wakes hardware, drains responses, completes synchronous flows, and coordinates firmware power collapse.
- Risks and study notes: correctness depends on ring-buffer arithmetic, packet-size trust, and memory barriers (`rmb/wmb/mb`) around shared-memory queue state. There are many version-specific branches for V1/V4/V6/Iris variants, so regressions often hide in hardware-specific suspend/interrupt paths. `venus_read_queue()` drops oversized/bad packets by jumping read index to writer, which is robust against lockup but can hide root-cause firmware corruption.
