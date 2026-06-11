# Research: sources/bpf-next/drivers/hwtracing/intel_th/sth.c

Source group: `group-001905-7bff07b6628d`
Grouped report: `Docs/researches/groups/group-001905-7bff07b6628d_research.md`

## `sources/bpf-next/drivers/hwtracing/intel_th/sth.c`
- Software Trace Hub driver that registers Intel TH STH as a generic STM device and implements packet emission/linking through STM callbacks.
- Important symbols: `struct sth_device`; packet writer `sth_stm_packet()`; physical MMIO exposure via `sth_stm_mmio_addr()`; `sth_stm_link()` calls `intel_th_set_output()` to route a source master.
- Dependencies/integration: consumes two MMIO resources from Intel TH core (`STH` regs and software-channel window); integrates tightly with the generic STM subsystem via `stm_register_device()`.
- Risks/study notes: packet path must preserve STP encoding details and width handling; on 32-bit builds payload writes are capped at 4 bytes.
