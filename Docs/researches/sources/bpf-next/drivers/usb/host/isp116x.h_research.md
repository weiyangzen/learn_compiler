# Research: sources/bpf-next/drivers/usb/host/isp116x.h

Source group: `group-003433-5105d09b5672`
Grouped report: `Docs/researches/groups/group-003433-5105d09b5672_research.md`

## `sources/bpf-next/drivers/usb/host/isp116x.h`
- Purpose: ISP116x hardware register map, PTD format, scheduling constants, state structs, delay/access helpers, and debug macros.
- Important symbols/config: load limits (`MAX_LOAD_LIMIT`, `MAX_TRANSFER_SIZE_*`, `BYTE_TIME_*`), register offsets/bits (`HCCONTROL`, `HCINTSTAT`, root-hub registers, `HCuPINT*`, `HCBUFSTAT`, etc.), `struct ptd` plus accessor macros, `cc_to_error[]`, `struct isp116x`, `struct isp116x_ep`, and inline register IO helpers (`isp116x_read_reg16/32`, `isp116x_write_reg16/32`).
- Dependencies: platform delay callback in `isp116x_platform_data`, Linux USB endpoint/URB toggles, and MMIO accessors. Debug helpers optionally depend on `seq_file`.
- Integration role: defines the chip-facing ABI for `isp116x-hcd.c`, especially PTD bit layout and register access timing. It also centralizes periodic tree sizing (`PERIODIC_SIZE`) and schedule bookkeeping fields.
- Risks/study notes: hardware access is intentionally out-of-line and delay-heavy; changing delay mode changes correctness assumptions. PTD `cc_to_error[]` is the authoritative status mapping used by completion logic. `struct isp116x` embeds the live schedule state and must stay coherent with frame/IRQ handling.
