# Research: sources/bpf-next/drivers/scsi/elx/efct/efct_unsol.h

Source group: `group-003196-b74fead65498`
Grouped report: `Docs/researches/groups/group-003196-b74fead65498_research.md`

## `sources/bpf-next/drivers/scsi/elx/efct/efct_unsol.h`
Purpose: minimal header declaring unsolicited frame entrypoints.

Important symbols/configuration:
- Exports `efct_unsolicited_cb()`, `efct_dispatch_fcp_cmd()`, `efct_node_recv_abts_frame()`.

Dependencies:
- Implicitly depends on `struct efc_hw_sequence` and target node definitions from other headers.

Integration role:
- Lets hardware RX code and other transport logic call into the unsolicited-frame dispatcher without exposing implementation details.

Risks:
- Header guard name `__OSC_UNSOL_H__` does not match file prefix; harmless but inconsistent.
- Very thin interface means most semantics are only documented in implementation.

Study notes:
- Use together with `efct_hw_queues.c` and `efct_unsol.c`; this header alone carries almost no behavioral information.
