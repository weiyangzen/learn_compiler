# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z16/pai_ext.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z16/pai_ext.json`
Purpose: z16 `PAI-EXT` counters for NNPA function-level usage and selected operation conditions. Important symbols include `NNPA_ALL`, per-op counters such as `NNPA_ADD`, `NNPA_CONVOLUTION`, `NNPA_MATMUL_OP`, and condition-like buckets such as `NNPA_SMALLBATCH`, `NNPA_1MFRAME`, and `NNPA_ACCESSEXCEPT`. Integration role is AI-assist observability distinct from generic CPU counters. Risks/study notes: several names are marked reserved or reference “conditions as described in Common Operation,” but that referenced semantic context is not present in this prompt.
