# Research: sources/bpf-next/drivers/usb/fotg210/fotg210-hcd.h

Source group: `group-003413-625e614ba5b2`
Grouped report: `Docs/researches/groups/group-003413-625e614ba5b2_research.md`

## `sources/bpf-next/drivers/usb/fotg210/fotg210-hcd.h`

- Purpose: host-controller private ABI for the FOTG210 HCD. It defines register blocks, EHCI-like descriptor layouts, queue state objects, scheduling metadata, endian wrappers, and helper macros used by the `.c` implementation.
- Important symbols/configuration:
  - `struct fotg210_hcd` is the core runtime state: timers, lock, async/periodic queues, root-hub port bits, DMA pools, stats, and shared controller pointer.
  - Hardware descriptor structs: `fotg210_qtd`, `fotg210_qh_hw`, `fotg210_qh`, `fotg210_itd`, `fotg210_fstn`, `fotg210_iso_stream`, `fotg210_iso_sched`.
  - Register definitions: `fotg210_caps`, `fotg210_regs`, plus `CMD_*`, `STS_*`, `PORT_*`, `QTD_*`, `QH_*`, and iTD bitfields.
  - Event enum `fotg210_hrtimer_event` is contractually tied to arrays in the C file.
- Dependencies/integration:
  - Includes `linux/usb/ehci-dbgp.h` for debug-port support.
  - Exposes `hcd_to_fotg210()` / `fotg210_to_hcd()` bridge helpers to Linux USB core objects.
  - Shared root-hub speed helpers use OTG CSR bits rather than only EHCI `PORTSC`.
- Risks:
  - Endianness comments describe dynamic BE/LE support, but visible helpers are effectively little-endian only (`readl/writel`, `cpu_to_le32`, `le32_to_cpu`, BE feature macros hardwired to `0`).
  - `FOTG210_MAX_ROOT_PORTS` is fixed at `1`; any wider hardware variant would need structural changes, not just register decoding.
  - Multiple low-level macros encode pointer tags and alignment assumptions; descriptor corruption bugs will often manifest as schedule traversal failures rather than obvious faults.
- Study notes:
  - Read this header before the C file; most of the C logic is manipulating these exact overlays and state flags.
  - The most important mental model is the split between hardware-visible fields (`hw_*`) and software-only linkage/list state.
