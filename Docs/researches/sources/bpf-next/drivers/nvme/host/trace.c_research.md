# Research: sources/bpf-next/drivers/nvme/host/trace.c

Source group: `group-002935-cd2c4fc43036`
Grouped report: `Docs/researches/groups/group-002935-cd2c4fc43036_research.md`

## `sources/bpf-next/drivers/nvme/host/trace.c`
- Purpose: String-formatting helpers for NVMe host tracepoints. It decodes command dwords into readable trace text for admin, NVM, and fabrics commands.
- Important symbols/configuration:
  - One helper per command family/opcode, e.g. `nvme_trace_create_sq`, `nvme_trace_read_write`, `nvme_trace_zone_mgmt_send`, `nvme_trace_fabrics_connect`.
  - Dispatch entry points: `nvme_trace_parse_admin_cmd`, `nvme_trace_parse_nvm_cmd`, `nvme_trace_parse_fabrics_cmd`.
  - `nvme_trace_common` / `nvme_trace_fabrics_common` are fallbacks that dump raw bytes.
  - `nvme_trace_disk_name` prepends `disk=<name>, ` when a disk is present.
- Dependencies:
  - `trace_seq` formatting API.
  - NVMe opcode/type constants via `trace.h`/`nvme.h`.
  - `get_unaligned_le*` helpers because command payloads are byte arrays.
- Integration role:
  - Used by tracepoint print formats in `trace.h` to render `nvme_setup_cmd` and related events.
  - Exported tracepoint symbol `nvme_sq` lets other code attach to the submission-queue tracepoint.
- Risks / tricky areas:
  - Parsers assume the caller passes at least 24 bytes of command payload; bounds are not checked here.
  - Output correctness depends on keeping opcode-specific field decoding aligned with the NVMe spec.
  - Several textual tables treat unknown values as `"reserved"`/`"Unknown"` rather than failing, so traces can hide spec drift.
- Study notes:
  - This file is decode-only; there is no tracing registration logic here.
  - Zoned namespace and reservation command decoders are useful for understanding which optional NVMe features the host side traces explicitly recognize.
