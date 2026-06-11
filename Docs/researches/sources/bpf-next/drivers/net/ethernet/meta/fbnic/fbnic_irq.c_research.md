# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_irq.c

Source group: `group-002585-b94cd0d86a58`
Grouped report: `Docs/researches/groups/group-002585-b94cd0d86a58_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_irq.c`
- Purpose: manages MSI-X allocation, wrapper helpers for requesting/freeing IRQs, firmware mailbox IRQ bringup/teardown, MAC/PCS link IRQ, NAPI vector IRQ sharing, and an offline MSI-X self-test.
- Important symbols/configuration: `fbnic_fw_request_mbx()` requests the firmware vector and calls `__fbnic_fw_enable_mbx()` to initialize/poll the mailbox; `fbnic_mac_request_irq()` wires the PCS cause to `FBNIC_PCS_MSIX_ENTRY`; `fbnic_msix_test()` systematically exercises mask/set/clear behavior on non-NAPI vectors; `fbnic_alloc_irqs()` sizes MSI-X allocation from non-NAPI vectors plus up to `min(num_online_cpus(), FBNIC_MAX_RXQS)`.
- Dependencies: PCI MSI-X APIs, mailbox transport (`fbnic_mbx_*`), MAC link hooks, queue/NAPI clean handler from `fbnic_txrx.h`, and interrupt register definitions from `fbnic_csr.h`.
- Integration role: this is the interrupt lifecycle hub. It bridges PCI IRQ vectors to firmware mailbox processing, link events, and per-NAPI queue processing, and it provides the hardware interrupt validation used by ethtool self-tests.
- Risks: mailbox shutdown order matters: IRQ disable/mask, then `fbnic_mbx_flush_tx()`, then clean. The MSI-X self-test manipulates live interrupt state and assumes exclusive control during the offline test. `fbnic_fw_request_mbx()` assigns `fbd->fw_msix_vector` even after enable failure, so callers must follow the return code carefully.
- Study notes: split the file into three domains: firmware IRQ, MAC IRQ, generic/NAPI IRQ helpers. The self-test is a precise description of the interrupt semantics the driver expects from the device.
