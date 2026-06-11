# Research: sources/bpf-next/drivers/platform/surface/aggregator/ssh_parser.c

Source group: `group-003077-83c503cf1918`
Grouped report: `Docs/researches/groups/group-003077-83c503cf1918_research.md`

## `sources/bpf-next/drivers/platform/surface/aggregator/ssh_parser.c`
Provides zero-copy SSH frame parsing: CRC validation, SYN discovery, frame/payload extraction, and command-payload parsing. Main symbols are `sshp_find_syn()`, `sshp_parse_frame()`, and `sshp_parse_command()`, all operating on `ssam_span` slices and validating against `SSH_MESSAGE_LENGTH()` / `SSH_MSG_SYN`. Integration is directly from packet-layer RX; notable risk is that `sshp_find_syn()` has no explicit zero-length guard yet accesses `src->len - 1`, so callers must not pass an empty span.
