# Research: sources/bcc/examples/tracing/dddos.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/tracing/dddos.py`
- Purpose: rudimentary DDoS detector based on unusually small inter-arrival times of packets entering `ip_rcv`.
- Key symbols/config: `rcv_packets` hash stores last packet count/timestamp in slots 0 and 1; when more than `MAX_NB_PACKETS` consecutive packets arrive within `LEGAL_DIFF_TIMESTAMP_PACKETS` ns, a perf event is emitted.
- Integration/risk/study notes: deliberately simplistic heuristic with high false-positive risk; good study note for stateful timing in BPF, not for production IDS design.
