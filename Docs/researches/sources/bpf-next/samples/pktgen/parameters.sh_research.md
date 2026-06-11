# Research: sources/bpf-next/samples/pktgen/parameters.sh

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/pktgen/parameters.sh`
- Purpose: shared command-line parsing and default setup for pktgen scripts.
- Key symbols: `getopts` exports environment variables like `DEV`, `PKT_SIZE`, `DEST_IP`, `THREADS`, `BURST`, `IP6`, `APPEND`, `UDP_CSUM`; post-parse defaults set packet size, thread bounds, and load `pktgen` if `/proc/net/pktgen` is absent.
- Dependencies/integration: sourced after `functions.sh`; consumers rely on exported vars such as `F_THREAD`, `L_THREAD`, and validated destination settings.
- Risks/study notes: this script mutates global shell state heavily by design; `DEST_IP`/`DST_MAC` are warned, not required, because individual benchmark scripts may fill defaults later.
