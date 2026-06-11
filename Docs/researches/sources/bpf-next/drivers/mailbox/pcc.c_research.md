# Research: sources/bpf-next/drivers/mailbox/pcc.c

Source group: `group-002072-dfba54666b07`
Grouped report: `Docs/researches/groups/group-002072-dfba54666b07_research.md`

## `sources/bpf-next/drivers/mailbox/pcc.c`
- Purpose: ACPI PCC mailbox controller implementing Platform Communication Channel transport over ACPI PCCT-described shared memory plus doorbell/interrupt registers.
- Important symbols/config: `pcc_chan_info` wraps the exported `pcc_mbox_chan` with parsed doorbell, ACK, command-complete, command-update, and error-status register descriptors; ACPI subspace type determines which register blocks exist and how command completion is interpreted.
- Core flow: module init parses PCCT to count valid subspaces, creates a synthetic platform device, then probe walks PCCT entries again to fill `chan_info`; `pcc_send_data()` updates the command-complete register and rings the doorbell; IRQ path ACKs the platform interrupt, checks command completion and error bits, emits `mbox_chan_received_data(NULL)` plus `mbox_chan_txdone()`, and for slave subspaces optionally rings the doorbell back after setting completion.
- Dependencies/integration: heavy ACPI dependency (`acpi_get_table`, `acpi_register_gsi`, GAS reads/writes, shared memory ioremap); clients use exported `pcc_mbox_request_channel()`/`pcc_mbox_free_channel()` rather than generic OF lookup to obtain a `pcc_mbox_chan` with direct shared-memory metadata.
- Risks/study notes: shared-memory mapping happens per client request and is unmapped on free; controller registration is unmanaged (`mbox_controller_register()`); shared level-triggered platform IRQs require an ACK register, enforced during parsing.
