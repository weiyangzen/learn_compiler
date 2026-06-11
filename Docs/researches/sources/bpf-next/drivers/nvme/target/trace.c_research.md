# Research: sources/bpf-next/drivers/nvme/target/trace.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvme/target/trace.c`
Purpose: stringifies NVMe target request fields for tracepoints, turning raw `cdw10`/fabric-specific payload bytes into readable trace text.

Important symbols: `nvmet_trace_parse_admin_cmd()`, `nvmet_trace_parse_nvm_cmd()`, and `nvmet_trace_parse_fabrics_cmd()` are the main dispatchers; helpers decode specific opcodes like identify/features/read-write/zone mgmt/reservations/auth. All helpers use `get_unaligned_le*()` plus `trace_seq_printf()` and terminate with `trace_seq_putc(p, 0)`.

Dependencies/integration: depends on `trace.h`, kernel trace infrastructure, NVMe opcode constants, and unaligned little-endian accessors. It is consumed by the `TP_printk()` logic in `trace.h`.

Risks/study notes: parser coverage is selective, so unknown opcodes fall back to hex dumping via `nvmet_trace_common()`/`nvmet_trace_fabrics_common()`. Formatting is trace-only, but any field misdecode here directly degrades observability. Zone/reservation helpers embed spec tables locally; updating for new opcodes requires keeping those mappings current.
