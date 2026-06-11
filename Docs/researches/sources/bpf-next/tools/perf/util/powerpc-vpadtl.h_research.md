# Research: sources/bpf-next/tools/perf/util/powerpc-vpadtl.h

Source group: `group-004558-5dc18739747e`
Grouped report: `Docs/researches/groups/group-004558-5dc18739747e_research.md`

## `sources/bpf-next/tools/perf/util/powerpc-vpadtl.h`
Small interface header for the PowerPC VPA DTL auxtrace reader. It defines the auxtrace-info private field index enum, total private payload size macro, and declares `powerpc_vpadtl_process_auxtrace_info()`. Integration role: it is the handoff point from generic auxtrace dispatch into the PowerPC-specific decoder. Study note: the enum values are ABI-relevant because they index `auxtrace_info->priv[]`.
