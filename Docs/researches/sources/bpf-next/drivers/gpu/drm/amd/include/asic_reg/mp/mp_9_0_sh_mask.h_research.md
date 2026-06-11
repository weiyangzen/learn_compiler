# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_9_0_sh_mask.h

Source group: `group-001507-bc5b20544b1e`
Grouped report: `Docs/researches/groups/group-001507-bc5b20544b1e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_9_0_sh_mask.h`
Purpose: bitfield definitions for MP 9.0 registers, covering both SMN-facing and public/MMIO-facing variants.

Important symbols/configuration:
- `MP0_SMN_*` and `MP1_SMN_*` define field layouts for SMN mailbox, active-function, interrupt, FPS, and scratch registers.
- Large public-block coverage exists beyond the offset excerpt: `MP0_SOC_INFO`, `MP0_FW_INTF`, `MP0/MP1_C2PMSG_*`, `P2CMSG_*`, `P2SMSG_*`, `S2PMSG_*`, message attributes, firmware flags, public scratch, and clock/sleep controls like `CGTT_DRM_CLK_CTRL0` and `DRM_LIGHT_SLEEP_CTRL`.
- `ACTIVE_FCN_ID` fields expose virtualization state via `VFID` and `VF`.
- Firmware/public control fields include `MP1_FIRMWARE_FLAGS__INTERRUPTS_ENABLED` and reset bits in `MP1_SMN_PUB_CTRL` / `MP1_PUB_CTRL`.

Dependencies/integration role:
- Intended to be used with `mp_9_0_offset.h` and with other public-register offset headers not shown here, since this mask file covers more symbols than that one offset file exposes.
- Encodes hardware-visible protocol fields for mailbox, interrupt, virtualization, and clock/power control paths.

Risks:
- There are two distinct interrupt field layouts for similarly named registers:
  - `MP0_SMN_IH_SW_INT` / `MP1_SMN_IH_SW_INT`: `VALID` at bit 0, `ID` starting at bit 1.
  - `MP0_IH_SW_INT` / `MP1_IH_SW_INT`: `ID` at bit 0, `VALID` at bit 8.
  Mixing SMN and public variants would corrupt interrupt signaling.
- The mask file spans more address domains than the visible offset file, so consumers must ensure they include the correct offset source for each macro family.
- Many registers are full-width payload mailboxes; protocol semantics are external and easy to misuse if code treats all messages uniformly.

Study notes:
- This header is more than a mailbox companion; it also describes public firmware, virtualization, and clock/power registers.
- The main thing to memorize is the domain split: `*_SMN_*` versus public/non-SMN symbols often describe related concepts with different encodings.
