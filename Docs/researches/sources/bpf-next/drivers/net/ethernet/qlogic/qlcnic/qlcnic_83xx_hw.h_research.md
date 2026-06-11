# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_83xx_hw.h

Source group: `group-002625-9b5456e0e8a1`
Grouped report: `Docs/researches/groups/group-002625-9b5456e0e8a1_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_83xx_hw.h`

- Purpose: 83xx-specific hardware definition header. It supplies register offsets, mailbox/flash/IDC constants, packed request/response structs, helper macros for decoding link/AEN/firmware state, and function prototypes implemented in `qlcnic_83xx_hw.c` and related 83xx files.
- Important symbols/configuration:
  - BAR/register layout: `QLC_83XX_CRB_WIN_*`, semaphore registers, INTx registers, flash register addresses.
  - Mailbox protocol structs: `qlcnic_sds_mbx`, `qlcnic_rds_mbx`, `qlcnic_rcv_mbx_out`, `qlcnic_tx_mbx`, `qlcnic_tx_mbx_out`, `qlcnic_intrpt_config`, `qlcnic_macvlan_mbx`.
  - IDC/runtime support: `struct qlc_83xx_idc`, `enum qlcnic_83xx_states`, mailbox response state enums.
  - Link/pause/LED decoding macros: `QLC_83XX_CURRENT_LINK_SPEED`, `QLC_83XX_SFP_MODULE_TYPE`, `QLC_83XX_AUTONEG`, `QLC_83XX_CFG_STD_*`, `QLC_83XX_LED_CONFIG`.
  - Flash control constants: erase/write/read signatures, polling thresholds, lock timeout, sector size.
  - Function prototype surface is broad: mailbox, intr, flash, link settings, stats, AER, IDC, minidump, vNIC, memory writes.
- Dependencies: includes `qlcnic_hw.h` and Linux basic types/ethernet helpers; many constants rely on generic macros like `BIT_*`, `LSW/MSW/LSB/MSB`, and shared `qlcnic` structs.
- Integration role: this is the ABI companion to `qlcnic_83xx_hw.c`. The enum `qlc_83xx_ext_regs` must stay in sync with `qlcnic_83xx_ext_reg_tbl[]`, and the packed mailbox structs must match the sizes assumed in `qlcnic_83xx_mbx_tbl`.
- Risks:
  - Endian-conditional struct layouts are critical; mailbox fields are manually packed into `u32` arrays in the C file.
  - Many macros encode magic hardware values and signatures; incorrect edits would silently break firmware interaction.
  - Similar names across generic and 83xx-specific layers can be easy to confuse (`QLCNIC_*` vs `QLC_83XX_*`).
- Study notes: use this as the reference map while reading `qlcnic_83xx_hw.c`; especially correlate enum register indices with the `.c` register tables and match mailbox struct layouts to the command-encoding code.
