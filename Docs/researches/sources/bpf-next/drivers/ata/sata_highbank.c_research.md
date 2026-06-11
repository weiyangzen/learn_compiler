# Research: sources/bpf-next/drivers/ata/sata_highbank.c

Source group: `group-001049-c6fad1bb4b6d`
Grouped report: `Docs/researches/groups/group-001049-c6fad1bb4b6d_research.md`

## `sources/bpf-next/drivers/ata/sata_highbank.c`
- Purpose: Calxeda Highbank AHCI platform variant with custom combo-PHY handling and SGPIO enclosure LED support.
- Key symbols/config: `port_data[]` maps SATA ports to PHY lanes/devices and TX attenuation; combo PHY access uses CR register protocol (`combo_phy_read/write()`); `ahci_highbank_hardreset()` overrides AHCI hardreset to retry link bring-up aggressively and adjust PHY RX/TX overrides; `ecx_transmit_led_message()` bit-bangs SGPIO lines from EM LED messages.
- Dependencies/integration: extends generic `ahci_ops` and AHCI platform setup, adds enclosure-management flags in `highbank_set_em_messages()`, uses GPIO descriptors for SGPIO, and parses PHY layout from OF properties like `calxeda,port-phys` and `calxeda,tx-atten`.
- Risks/study notes: many globals (`port_data`, spinlocks) imply shared PHY/SGPIO hardware; hardreset retry policy is explicitly a workaround for unreliable Gen3 bring-up; LED mapping depends on DT-provided slot ordering and extra pre/post clocks.
