# Research: sources/bpf-next/tools/perf/util/bpf_counter.h

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_counter.h`
- Purpose: public interface for perf-side BPF counter helpers.
- Important symbols/config: op typedefs, `struct bpf_counter_ops`, exported lifecycle functions (`load/enable/disable/read/destroy/install_pe`), plus shared helpers `bperf_trigger_reading()` and `set_max_rlimit()`.
- Dependencies/integration: gated by `HAVE_BPF_SKEL`; non-BPF builds get inline stubs returning success or `-EAGAIN`.
- Risks: ABI depends on `evsel` fields populated elsewhere; stub behavior means callers must tolerate silent no-op on builds without skeleton support.
- Study notes: this header defines the contract used by `bpf_counter.c` and `bpf_counter_cgroup.c`.
