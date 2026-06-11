# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/farch_regs.h

Source group: `group-002640-014b7d991b8f`
Grouped report: `Docs/researches/groups/group-002640-014b7d991b8f_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/farch_regs.h`
Purpose: master Falcon/Siena hardware register map and on-wire/on-host layout description. It defines MMIO/SRAM table offsets, bitfield positions/widths, enum values, event formats, descriptor formats, and a small set of pseudo-register helpers.

Important symbols/configuration: the naming convention is the main API surface: `FR_*` register addresses, `FRF_*` register fields, `FFE_*` enum values, `FSF_*` structure/event fields, `FSE_*` event enums. Revision scoping is encoded in names (`A/B/C` min rev, optional max rev), and later pseudo-defines normalize split fields such as combined frame-size fields, queue doorbell dword offsets, SRAM bank-size aliases, and MAC-address split helpers.

Dependencies/integration role: this header is the contract consumed by low-level I/O helpers, queue setup, interrupt/event decoding, filter programming, MAC/PHY control, and register-dump logic. `nic.c` directly uses many `FR_*` constants to build dump tables; `io.h` helpers rely on register width assumptions documented here; filter/queue code will use the event/descriptor field macros.

Risks: the file is extremely manual and revision-dense, so aliasing the same offset for different chips/features is easy to misuse. Comments identify write-only, read-clear, indirect, and partially readable registers, but those semantics are not enforced by types. Any incorrect `LBN/WIDTH` pair silently corrupts bit packing, especially for mixed-width 128-bit CSRs and descriptor/event formats.

Study notes: treat this as the Falcon ABI reference. Start with queue/event registers (`EVQ_*`, `{RX,TX}_DESC_*`, pointer tables), then filter tables, then MAC/PHY/MDIO blocks. The pseudo-register section is especially important because it captures driver-specific access patterns that are not obvious from raw register definitions.
