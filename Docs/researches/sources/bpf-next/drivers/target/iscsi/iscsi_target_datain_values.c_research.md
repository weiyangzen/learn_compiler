# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_datain_values.c

Source group: `group-003354-ca9ac30ef829`
Grouped report: `Docs/researches/groups/group-003354-ca9ac30ef829_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_datain_values.c`
- Purpose: computes outbound DataIN PDU offsets, lengths, flags, and DataSN progression for all combinations of `DataSequenceInOrder` and `DataPDUInOrder`, including recovery retransmission.
- Important symbols: datain request lifecycle `iscsit_allocate_datain_req()`, `iscsit_attach_datain_req()`, `iscsit_free_*()`; four policy functions `iscsit_set_datain_values_{yes,no}_and_{yes,no}()`; dispatcher `iscsit_get_datain_values()`.
- Dependencies: session negotiation values (`MaxBurstLength`, `MaxRecvDataSegmentLength`, ERL flags), sequence/PDU holders from `iscsi_target_seq_pdu_list.h`, and recovery setup from ERL1 helpers.
- Integration role: used when transmitting read data so the target honors negotiated ordering semantics and can resume correctly during DataIN recovery.
- Risks: behavior depends heavily on mutable per-command/per-recovery counters; wrong initialization of `seq_list`/`pdu_list` elsewhere will surface here as silent mis-segmentation; completion semantics differ between normal and recovery paths.
- Study notes: compare the four variants side by side; the main axes are whether offsets come from global command progress vs sequence state, and whether layout is precomputed from `pdu` holders.
