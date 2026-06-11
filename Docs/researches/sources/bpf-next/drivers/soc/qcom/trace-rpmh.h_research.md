# Research: sources/bpf-next/drivers/soc/qcom/trace-rpmh.h

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/qcom/trace-rpmh.h`
Purpose: Tracepoints for RPMh transaction send and completion.

Important symbols/configuration: `rpmh_tx_done` logs driver name, TCS mode, first command address/data from `struct tcs_request`; `rpmh_send_msg` logs state (`sleep`/`wake`/`active`), header, address/data, and `wait` bit from `struct tcs_cmd`. `TRACE_SYSTEM` is `rpmh`.

Dependencies/integration: Requires `rpmh-internal.h` for `struct rsc_drv`, `struct tcs_request`, `struct tcs_cmd`, and RPMh state enums.

Risks/study notes: Both events only record command 0 of a request, so multi-command TCS payloads are partially visible. Good for timing/correlation, not full protocol reconstruction.
