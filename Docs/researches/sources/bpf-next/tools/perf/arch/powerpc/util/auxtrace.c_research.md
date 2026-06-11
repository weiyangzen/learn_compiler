# Research: sources/bpf-next/tools/perf/arch/powerpc/util/auxtrace.c

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/powerpc/util/auxtrace.c`
**Purpose:** Enables auxtrace recording for PowerPC `vpa_dtl` events. **Key symbols/config:** `auxtrace_record__init()` searches the evlist for an event name starting with `"vpa_dtl"`, moves it to the front, marks `needs_auxtrace_mmap`, allocates an `auxtrace_record`, and wires callbacks; `powerpc_vpadtl_recording_options()` forces `full_auxtrace` and default mmap sizes. **Dependencies/integration:** hooks into perf record/session auxtrace plumbing and uses `PERF_AUXTRACE_VPA_DTL`. **Risks/study notes:** matching is name-based rather than type/config-based; ordering of the auxtrace event is explicitly significant.
