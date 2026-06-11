# Research: sources/bpf-next/drivers/net/ethernet/realtek/r8169_firmware.h

Source group: `group-002630-b89e7fa66ad1`
Grouped report: `Docs/researches/groups/group-002630-b89e7fa66ad1_research.md`

## `sources/bpf-next/drivers/net/ethernet/realtek/r8169_firmware.h`
- Purpose: firmware helper types and public API for the `r8169` firmware interpreter.
- Important symbols: callback typedefs `rtl_fw_write_t`/`rtl_fw_read_t`; `RTL_VER_SIZE`; `struct rtl_fw`, which bundles device pointers, callback table, firmware blob, version string, and parsed opcode span.
- Dependencies/integration: used by `r8169_firmware.c` and whichever `r8169` main/PHY code constructs firmware requests.
- Risks/study notes: `rtl_fw` assumes caller supplies four access callbacks covering both PHY and MAC-MCU register spaces; firmware execution safety depends on those callbacks matching the target silicon.
