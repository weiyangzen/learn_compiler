# Research: sources/bpf-next/drivers/mailbox/cix-mailbox.c

Source group: `group-002071-8d879e930544`
Grouped report: `Docs/researches/groups/group-002071-8d879e930544_research.md`

## `sources/bpf-next/drivers/mailbox/cix-mailbox.c`
- Purpose and key symbols: CIX mailbox with 11 channels spanning four transport styles: fast, doorbell, FIFO, and register-window transfers. `struct cix_mbox_con_priv` encodes channel type/index, and `union cix_mbox_msg_reg_fifo` defines the visible register/FIFO payload format.
- Dependencies and integration: one DT-selected instance is either TX or RX (`cix,mbox-dir`), all channels share one IRQ number, and startup programs interrupt enables differently per channel type and direction. The mailbox framework sees all 11 channels with built-in `con_priv`.
- Risks and study notes: the driver calls `request_irq()`/`free_irq()` per channel on the same shared IRQ line, which is unusual and worth validating against multi-channel consumers. FIFO/register receive paths pass stack buffers to `mbox_chan_received_data()`, so client callback expectations about data lifetime matter.
