# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_varlen.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_varlen.c`
- Purpose/integration: tests variable-length string reads and length typing across raw tracepoint and tracepoint variants using both signed and unsigned length variables.
- Key symbols/deps/risks: input buffers `buf_in1/2`, capture gate `test_pid`/`capture`, payload buffers `payload1..4`, and handlers `handler64_unsigned`, `handler64_signed`, `handler32_unsigned`, `handler32_signed`. The point is subtle type handling of `bpf_probe_read_kernel_str()` results, including one intentionally bad read into `payload_bad`.
