# Research: sources/bpftrace/src/attached_probe.cpp

Source group: `group-004691-b2c47bf976bb`
Grouped report: `Docs/researches/groups/group-004691-b2c47bf976bb_research.md`

## `sources/bpftrace/src/attached_probe.cpp`
- Purpose: implements probe attachment mechanics across kprobes, uprobes, USDT, tracepoints, perf events, iterators, raw tracepoints, and watchpoints.
- Important symbols:
  - Utility functions: `is_return_type`, `progtype`, `progtypeName`, `eventprefix`, `eventname`, `resolve_offset_*`, `check_alignment`, `open_perf_event`.
  - Error type plumbing: `AttachError::log`.
  - Concrete attachers: `AttachedKprobeProbe`, `AttachedMultiKprobeProbe`, `AttachedUprobeProbe`, `AttachedMultiUprobeProbe`, `AttachedUSDTProbe`, `AttachedTracepointProbe`, `AttachedProfileProbe`, `AttachedIntervalProbe`, `AttachedSoftwareProbe`, `AttachedHardwareProbe`, `AttachedFentryProbe`, `AttachedRawtracepointProbe`, `AttachedIterProbe`, `AttachedWatchpointProbe`.
  - Factory: `AttachedProbe::make`.
- Dependencies: libbpf/BCC attach APIs, ELF/symbol resolution, disassembler alignment checks, kernel perf APIs, CPU/thread enumeration helpers, probe metadata.
- Integration role: final runtime bridge from compiled BPF program objects to live kernel/user-space probe attachment.
- Risks:
  - Attachment behavior is highly probe-type-specific; expected attach type and offset resolution must match earlier codegen/program setup.
  - Safe mode meaningfully changes uprobe/kprobe offset validation and error handling.
  - Multi-probe variants depend on newer kernel/libbpf link types.
  - Some failures are partial and tolerated, especially watchpoints/perf events across CPUs/TIDs.
