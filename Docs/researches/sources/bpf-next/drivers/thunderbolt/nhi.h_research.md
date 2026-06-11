# Research: sources/bpf-next/drivers/thunderbolt/nhi.h

Source group: `group-003369-61f6cca99af7`
Grouped report: `Docs/researches/groups/group-003369-61f6cca99af7_research.md`

## `sources/bpf-next/drivers/thunderbolt/nhi.h`
- Purpose: NHI public declarations shared across the Thunderbolt core.
- Important symbols/config:
  - Firmware mode enum `nhi_fw_mode`.
  - Mailbox command enum `nhi_mailbox_cmd`.
  - `struct tb_nhi_ops` for platform-specific NHI hooks.
  - Large set of PCI device IDs covering Intel Thunderbolt 3/4/USB4 generations and related bridge IDs.
  - `PCI_CLASS_SERIAL_USB_USB4` class code.
- Dependencies: includes `linux/thunderbolt.h`; implementation hooks are in `nhi.c` and `nhi_ops.c`.
- Integration role: central identity/API header tying generic NHI code to device-specific ops and controller matching.
- Risks: the include guard name `DSL3510_H_` is legacy/misaligned with filename but functional.
- Study notes: useful as the authoritative list of hardware IDs supported in this subset.
