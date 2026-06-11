# Research: sources/bpf-next/include/scsi/libiscsi_tcp.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/libiscsi_tcp.h`
Purpose: TCP-specific iSCSI data-path helper layer on top of `libiscsi`. Important symbols are `struct iscsi_segment` for staged linear/SG receive-transmit assembly, `iscsi_tcp_recv` for header/data receive context, `iscsi_tcp_conn` for per-connection TCP receive state, and `iscsi_tcp_task` for R2T/data-out tracking. Dependencies are `libiscsi.h`, scatterlists, sk_buffs, CRC/digest handling, and the generic iSCSI task/session types. Integration role: provides shared helpers for header prep, skb receive parsing, segment completion/unmapping, digest generation, R2T pool management, and TCP-flavored connection setup/teardown. Risks/study notes: segment bookkeeping (`size`, `copied`, `total_*`, digest buffers, mapped SG state) is easy to corrupt; locking around `r2tpool`/`r2tqueue` is split into two spinlocks; offload vs non-offload callers must honor the `offloaded` receive flag and CRC pointer ownership.
