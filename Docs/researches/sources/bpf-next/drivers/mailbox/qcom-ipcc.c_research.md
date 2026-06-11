# Research: sources/bpf-next/drivers/mailbox/qcom-ipcc.c

Source group: `group-002072-dfba54666b07`
Grouped report: `Docs/researches/groups/group-002072-dfba54666b07_research.md`

## `sources/bpf-next/drivers/mailbox/qcom-ipcc.c`
- Purpose: Qualcomm IPCC driver combining an IRQ domain for inbound client/signal interrupts with an optional mailbox controller for outbound signal generation.
- Important symbols/config: hardware IDs pack `client_id` and `signal_id` into one 32-bit hwirq; mailbox channel state is `qcom_ipcc_chan_info { client_id, signal_id }`; mailbox channels are pre-sized by scanning all DT nodes referencing this controller in `mboxes`.
- Core flow: mailbox send composes the hwirq and writes it to `IPCC_REG_SEND_ID`; summary IRQ repeatedly reads `IPCC_REG_RECV_ID`, maps each pending hwirq into a Linux IRQ, clears it in hardware, and dispatches `generic_handle_irq()`; irqchip mask/unmask writes to the per-signal enable/disable registers.
- Dependencies/integration: DT interrupt spec is 3 cells (`client_id`, `signal_id`, IRQ type); mailbox phandle spec is 2 cells (`client_id`, `signal_id`); driver owns its own tree IRQ domain and also registers as a mailbox controller when at least one mailbox client exists.
- Risks/study notes: mailbox channels are allocated dynamically and marked busy by storing `con_priv`; `shutdown` just clears `con_priv`; probe disables firmware’s `CLEAR_ON_RECV_RD` mode to avoid destructive reads while draining multiple pending interrupts.
