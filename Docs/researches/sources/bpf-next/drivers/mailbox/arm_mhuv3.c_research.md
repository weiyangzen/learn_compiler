# Research: sources/bpf-next/drivers/mailbox/arm_mhuv3.c

Source group: `group-002071-8d879e930544`
Grouped report: `Docs/researches/groups/group-002071-8d879e930544_research.md`

## `sources/bpf-next/drivers/mailbox/arm_mhuv3.c`
- Purpose and key symbols: ARM MHUv3 mailbox controller driver with a large packed MMIO register model (`ctrl_page`, `pdbcw_page`, `mdbcw_page`, frame structs) and a transport abstraction via `struct mhuv3_protocol_ops`. Only Doorbell Extension is implemented end-to-end (`mhuv3_doorbell_ops`); FCE/FE are detected but logged as unsupported. DT cells are `(type, channel window, param)`.
- Dependencies and integration: plugs into `mbox_controller`, maps one hardware frame as PBX sender or MBX receiver, discovers capabilities from hardware (`feat_spt*`, `dbch_cfg0`, `aidr`, `iidr`), optionally enables AutoOp, wires combined IRQs, and instantiates mailbox channels per doorbell bit (`num_dbch + 1`, times 32 flags).
- Risks and study notes: the channel space explodes to `DB windows * 32`, so consumers must xlate carefully; `mhuv3_mbox_of_xlate()` dereferences `mhu->ext[type]` without a visible null guard; doorbell completion relies on `pending_db[]` bookkeeping plus spinlocks, so PBX polling/IRQ races and spurious combined interrupts are the critical paths to review.
