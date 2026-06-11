# Research: sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_aml.c

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_aml.c`
- AML/AML40 media-management and phylink support, including GPIO module events, firmware host-interface module/EEPROM commands, and fixed-link phylink setup for high-speed parts.
- Key routines: `txgbe_gpio_init_aml`, `txgbe_gpio_irq_handler_aml`, `txgbe_identify_module`, `txgbe_set_phy_link`, `txgbe_setup_link`, `txgbe_phylink_init_aml`, and AML-specific phylink MAC callbacks.
- Depends on firmware mailbox/hostif support, GPIO registers from `wx_type.h`, SFP/QSFP parsing structures from `txgbe_type.h`, and shared VF link notification helpers.
- Risks/study notes: module detection is asynchronous via service flags; supported link modes are derived entirely from SFF identification bytes visible here, so unsupported/transitional modules will fail link config. `txgbe_read_eeprom_hostif` copies 4-byte chunks regardless of requested length rounding, so callers must size buffers carefully.
