# Research: sources/bcc/examples/usdt_sample/scripts/bpf_text_shared.c

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/usdt_sample/scripts/bpf_text_shared.c`
Purpose: shared eBPF text fragment for the USDT sample scripts, containing start-probe handling, optional input-prefix filtering, and the `start_hash` correlation map. Other scripts append end-probe logic for specific outputs.

Important symbols/configuration: `filter()` compares an input string against the placeholder `FILTER_STRING`; `start_data_t` stores `operation_id`, `input`, and `start` timestamp. `trace_operation_start()` reads USDT arg 2 as a user string, applies `FILTER_STATEMENT`, reads arg 1 as the operation ID, and updates `start_hash`.

Dependencies/integration/risk/study notes: this file is text-templated by Python via string replacement, so placeholder correctness matters. The filter is prefix-only and fixed-size (`input[64]`), which simplifies verifier behavior but truncates long request strings.
