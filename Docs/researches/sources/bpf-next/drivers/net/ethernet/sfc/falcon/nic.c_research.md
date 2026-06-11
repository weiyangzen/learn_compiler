# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/nic.c

Source group: `group-002640-014b7d991b8f`
Grouped report: `Docs/researches/groups/group-002640-014b7d991b8f_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/nic.c`
Purpose: generic NIC-support implementation for buffer allocation, interrupt hookup/teardown, register dump enumeration, and hardware-stat decoding.

Important symbols/configuration: `ef4_nic_alloc_buffer()`/`ef4_nic_free_buffer()` manage coherent DMA buffers; `ef4_nic_event_present()`, `ef4_nic_event_test_start()`, and `ef4_nic_irq_test_start()` support self-tests; `ef4_nic_init_interrupt()` and `ef4_nic_fini_interrupt()` abstract legacy/MSI/MSI-X setup, including optional RFS CPU rmap allocation; `ef4_nic_regs` and `ef4_nic_reg_tables` define revision-filtered register-dump coverage; `ef4_nic_get_regs_len()` and `ef4_nic_get_regs()` serialize hardware state; `ef4_nic_describe_stats()` and `ef4_nic_update_stats()` convert typed DMA stats layouts into ethtool-facing arrays.

Dependencies/integration role: it binds together `farch_regs.h`, `io.h`, and the generic object model from `net_driver.h`/`nic.h`. The register-dump logic is the clearest consumer of the huge register header, and the interrupt code relies on `efx->type` handlers to complete the NIC-specific half of the contract.

Risks: register-dump coverage is manually curated; omissions or wrong revision bounds will silently produce incomplete dumps. Table dumping depends on step-size conventions (`4/8/16/32`) and assumes only known access types. Interrupt init failure unwinding is careful but nontrivial, especially when RFS mappings are present.

Study notes: the `ef4_nic_reg` and `ef4_nic_reg_table` arrays are a good map of which hardware blocks this driver actively considers stable/readable. They also reveal which registers are avoided because they are write-only, read-clear, indirect, or too large.
