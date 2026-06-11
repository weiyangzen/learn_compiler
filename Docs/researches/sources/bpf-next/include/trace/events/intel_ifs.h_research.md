# Research: sources/bpf-next/include/trace/events/intel_ifs.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/intel_ifs.h`
- Purpose: traces Intel In-Field Scan status and SBAF activation/status sequences.
- Important symbols: `ifs_status` and `ifs_sbaf`; both store raw status words plus batch/start/stop or bundle/program indices extracted from `union ifs_sbaf` and `union ifs_sbaf_status`.
- Dependencies/integration: depends on those union definitions from Intel IFS code. Risk/study note: status is logged as opaque `u64`; interpretation requires the matching bitfield definitions outside this header.
