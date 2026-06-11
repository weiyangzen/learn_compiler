## `sources/bpf-next/tools/power/cpupower/lib/powercap.h`
Declares the cpupower-side interface to Linux powercap/RAPL sysfs. `struct powercap_zone` models a zone tree under `/sys/devices/virtual/powercap`, with bounded child count/depth and feature bits for `power_uw` / `energy_uj`. Key APIs split into tree discovery (`powercap_init_zones`, `powercap_walk_zones`), global state (`powercap_get_enabled`, `powercap_set_enabled`, `powercap_get_driver`), and per-zone reads/writes. Integration role is as the ABI contract consumed by `powercap-info.c` and the RAPL idle monitor. Risks: fixed-size path/name buffers and hard-coded topology limits may truncate or miss newer zone layouts.

## `sources/bpf-next/tools/power/cpupower/utils/builtin.h`
Pure command-dispatch header for cpupower subcommands. It exposes `cmd_*` entry points used by the main binary for frequency, idle, powercap, monitor, and generic info/set operations. Dependencies are minimal, but signature consistency is important because `cpupower.c` stores these in a function-pointer table. Study note: this file shows the supported CLI surface of this subset.

## `sources/bpf-next/tools/power/cpupower/utils/cpufreq-info.c`
Implements `cpupower frequency-info`, combining sysfs/libcpufreq queries with x86-specific boost/MSR reporting. Important symbols are option handlers like `get_boost_mode`, `get_freq_kernel`, `get_latency`, `debug_output_one`, plus global formatting flags `human` and `no_rounding`. It depends on `cpufreq.h`, `helpers/sysfs.h`, `helpers/helpers.h`, `helpers/bitmask.h`, and architecture helpers such as `decode_pstates`, `msr_intel_get_turbo_ratio`, and `amd_pstate_show_perf_and_freq`. Integration role is a read-only diagnostic frontend over cpufreq, cpu vendor capability detection, and CPU selection masks. Risks: several linked-list walkers advance to the tail then free only the tail pointer, and `get_latency()` appears to invert the `get_epp()` check, so EPP support may incorrectly force an error path.

## `sources/bpf-next/tools/power/cpupower/utils/cpufreq-set.c`
Implements `cpupower frequency-set` for policy or fixed-frequency writes. Key logic is `string_to_frequency()` for unit-normalized parsing (`hz`..`thz` into kHz-ish internal units), `do_new_policy()` for merged policy updates, and `do_one_cpu()` for fast-path single-attribute writes. Dependencies include cpufreq setters, cpuidle CPU-state helpers, and the global CPU bitmask selection. Integration role is the mutating counterpart to `cpufreq-info.c`, with optional expansion to related CPUs. Risks: parsing/rounding in `string_to_frequency()` is nontrivial and easy to misread; related-CPU expansion mutates the selection set while iterating; governor input is copied into a stack buffer and passed via pointer, so it is only safe because writes happen before function return.

## `sources/bpf-next/tools/power/cpupower/utils/cpuidle-info.c`
Implements `cpupower idle-info`, exposing general driver/governor info and per-CPU idle state metadata. Important routines are `cpuidle_general_output`, `cpuidle_cpu_output`, and `proc_cpuidle_cpu_output`, which provide either human-oriented or `/proc`-style summaries. It depends on the cpuidle library API, sysfs online-state checks, and CPU bitmask helpers. Integration role is a read-only frontend over kernel cpuidle sysfs state. Risks: `cpuidle_exit(int fail)` ignores its argument and always exits failure, and formatting/typed constants are older-style C rather than hardened interfaces.

## `sources/bpf-next/tools/power/cpupower/utils/cpuidle-set.c`
Implements `cpupower idle-set`, enabling/disabling individual idle states, re-enabling all states, or toggling states by latency threshold. Key controls are `--disable`, `--enable`, `--disable-by-latency`, and `--enable-all`, with `cpuidle_state_disable`, `cpuidle_is_state_disabled`, and `cpuidle_state_latency` doing the actual work. It depends on CPU selection and online detection from shared helpers. Integration role is direct sysfs-backed state mutation for cpuidle policy experimentation. Risks: control flow is dense and mostly exits on parse failures; indentation is misleading in a few `printf` branches; no dry-run or confirmation exists for broad state changes.

## `sources/bpf-next/tools/power/cpupower/utils/cpupower-info.c`
Implements `cpupower info`, currently focused on Intel `perf-bias`. Important symbols are the bitfield `params`, the POWER-architecture early reject via `uname`, and `cpupower_intel_get_perf_bias`. Dependencies are shared locale/init helpers, sysfs online-state checking, and x86 capability bits in `cpupower_cpu_info`. Integration role is a small top-level command distinct from cpufreq/cpuidle-specific views. Risks: `if (!params.params) params.params = 0x7;` is odd given only one currently handled bit, suggesting either dead legacy behavior or a latent defaulting bug.

## `sources/bpf-next/tools/power/cpupower/utils/cpupower-set.c`
Implements `cpupower set` for Intel perf-bias, EPP, AMD pstate mode, and turbo/boost toggling. Key parsing targets are `--perf-bias`, `--epp`, `--amd-pstate-mode`, and `--turbo-boost`/`--boost`, with vendor-specific writes delegated to helper functions. Dependencies are the shared CPU capability struct, sysfs online-state checks, and helper setters in `misc.c`. Integration role is the high-level mutating control path for non-frequency-specific power policy knobs. Risks: option validation is strict but thin; some actions apply globally before per-CPU looping (`amd_pstate_mode`, turbo) while others are per-CPU, which matters when reasoning about partial failure semantics.

## `sources/bpf-next/tools/power/cpupower/utils/cpupower.c`
Main entry point for the cpupower CLI. It owns global process state (`cpupower_cpu_info`, `run_as_root`, `base_cpu`, `cpus_chosen`, `online_cpus`, `offline_cpus`), command registration, global option stripping (`-c`, `-h`, `-v`, debug), version/help output, and root/MSR setup. Dependencies span every subcommand plus bitmask/cpuinfo helpers. Integration role is central orchestration: discover CPUs, detect x86 capabilities, enforce root requirements, then dispatch. Risks: cleanup only happens on matched-command paths, `modprobe msr` is invoked through `system()`, and global mutable state makes behavior cross-file rather than purely local.

## `sources/bpf-next/tools/power/cpupower/utils/helpers/amd.c`
Contains AMD/Hygon-specific helpers for legacy HW P-state decoding, PCI boost-state discovery, and newer `amd-pstate` sysfs/CPPC reporting. Key symbols are `union core_pstate`, `decode_pstates`, `amd_pci_get_num_boost_states`, `amd_pstate_boost_init`, and `amd_pstate_show_perf_and_freq`. It depends on MSR access, libpci, ACPI CPPC helpers, cpufreq sysfs helpers, and the global detected CPU family/capability bits. Integration role is to supply AMD-specific frequency/boost detail to `cpufreq-info.c` and generic boost detection. Risks: bitfield layout assumptions are ABI-sensitive, family-specific formulas are easy to get wrong, and this code is compiled only on x86.

## `sources/bpf-next/tools/power/cpupower/utils/helpers/bitmask.c`
Implements a small userspace bitmask library used for CPU selection and online/offline tracking. Important symbols are allocation/free, bit setters/getters, list parsing (`bitmask_parselist` supports ranges and strides like `0-7:2`), and list formatting (`bitmask_displaylist`). Dependencies are only libc. Integration role is foundational infrastructure across almost every cpupower command. Risks: many operations are O(n) over CPU count, parser style uses assignment in loop conditions, and `bitmask_free`’s dead-pointer tripwire is diagnostic only.

## `sources/bpf-next/tools/power/cpupower/utils/helpers/bitmask.h`
Public header for the local bitmask helper. It defines `struct bitmask` and the parsing/display/manipulation APIs used throughout the utilities. Integration role is to abstract CPU set handling away from individual commands. Study note: this is intentionally a bundled subset of libbitmask rather than a direct external dependency.

## `sources/bpf-next/tools/power/cpupower/utils/helpers/cpuid.c`
Extracts vendor/family/model/stepping from `/proc/cpuinfo` and augments that with CPUID-derived capability bits. Key outputs are `CPUPOWER_CAP_*` flags such as invariant TSC, APERF, Intel perf-bias/turbo-ratio, AMD CPB/HW P-state/RDPRU, and `AMD_PSTATE` mode detection. Dependencies are `helpers/helpers.h`, `/proc/cpuinfo`, and x86 `<cpuid.h>` when available. Integration role is critical: many commands branch on `cpupower_cpu_info.vendor/family/caps`. Risks: parsing assumes `/proc/cpuinfo` formatting, only inspects `base_cpu`, and capability policy intentionally masks older AMD CPB/HW P-state flags when amd-pstate is active.

## `sources/bpf-next/tools/power/cpupower/utils/helpers/helpers.h`
Central shared header for cpupower utilities. It defines i18n macros, debug-print behavior, exported global state, CPU capability flags, the `cpupower_cpu_info` struct, x86-only helper declarations, and generic CPU-state utilities like `print_speed`. Dependencies include `libintl`, `locale`, local bitmask, and `<cpupower.h>`. Integration role is as the common cross-module contract tying CLI, sysfs, MSR, PCI, and monitor code together. Risks: global-state exposure makes ownership diffuse, and there is an unconditional `extern int be_verbose;` even when debug is compiled out.

## `sources/bpf-next/tools/power/cpupower/utils/helpers/misc.c`
Collects mixed helpers: boost support detection, Intel turbo/perf-bias/EPP setters, AMD pstate mode, generic boost sysfs access, CPU online/offline set collection, and frequency formatting. Important functions are `cpufreq_has_x86_boost_support`, `cpupower_set_intel_turbo_boost`, `cpupower_intel_{get,set}_perf_bias`, `cpupower_set_epp`, `cpupower_amd_pstate_enabled`, `get_cpustate`, and `print_speed`. Dependencies are cpufreq sysfs paths, AMD PCI/MSR helpers, bitmask utilities, and `cpupower_intern.h` for raw sysfs read/write helpers. Integration role is as the glue layer beneath both top-level commands and monitors. Risks: `print_online_cpus`/`print_offline_cpus` allocate but never free their buffers, and many sysfs writes assume fixed-width short buffers.

## `sources/bpf-next/tools/power/cpupower/utils/helpers/msr.c`
Minimal x86 MSR access helper. It exposes `read_msr`, `write_msr`, and `msr_intel_get_turbo_ratio`, all by reading `/dev/cpu/<n>/msr`. Dependencies are the kernel `msr` driver and capability gating from `cpupower_cpu_info`. Integration role is foundational for Intel and AMD monitor/boost/perf-bias features. Risks: uses `lseek(..., SEEK_CUR)` instead of absolute `SEEK_SET`, which works only because the file offset starts at 0 after open; errors are collapsed to `-1` without preserving detailed `errno`.

## `sources/bpf-next/tools/power/cpupower/utils/helpers/pci.c`
Small libpci wrapper for locating devices by domain/bus/slot/function/vendor/device. Key functions are `pci_acc_init` and the convenience `pci_slot_func_init`. Dependencies are x86 build guards and libpci. Integration role is support code for AMD boost-state and Fam14h idle monitoring. Risks: ownership is manual; callers must remember to `pci_cleanup`, and matching is limited to scanned devices visible to libpci.

## `sources/bpf-next/tools/power/cpupower/utils/helpers/sysfs.c`
Implements raw sysfs access for CPU online state and cpuidle data. Important areas are generic file reads, `sysfs_is_cpu_online`, idlestate existence/read/write helpers, string/numeric accessors (`name`, `desc`, `latency`, `usage`, `time`, `disable`), idlestate counting by directory walk, and cpuidle governor/driver reads. Dependencies are only libc/syscalls plus `sysfs.h`. Integration role is the low-level ABI layer beneath the cpuidle command family and some shared helpers. Risks: write path uses `sizeof(disable)` rather than string length when writing the `disable` file, directory existence assumptions are Linux-specific, and some stubbed sched functions always return `-ENODEV`.

## `sources/bpf-next/tools/power/cpupower/utils/helpers/sysfs.h`
Header for sysfs helper constants and APIs. It centralizes `PATH_TO_CPU`, line/path buffer sizes, CPU online queries, cpuidle state accessors, and generic sched hooks. Integration role is to keep sysfs ABI path conventions consistent across helpers and command code. Study note: `MAX_LINE_LEN`/`SYSFS_PATH_MAX` here differ from similarly named values in `powercap.h`, so callers must watch which header they are using.

## `sources/bpf-next/tools/power/cpupower/utils/helpers/topology.c`
Stub/incomplete topology helper source in the provided subset. Only headers/comments are present; no functions are visible here. Its comments indicate intended CPU hierarchy parsing and special handling for offline CPUs, likely backing monitor topology views elsewhere. Risk/study note: do not infer actual implementation from this file alone; monitor code clearly depends on topology APIs defined outside this visible excerpt.

## `sources/bpf-next/tools/power/cpupower/utils/idle_monitor/amd_fam14h_idle.c`
Implements an AMD family 12h/14h package-idle monitor using PCI config counters. Key states are `!PC0`, `PC1`, `PC6`, and `NBP1`; lifecycle is `amd_fam14h_register` -> `start`/`stop` -> `unregister`. Dependencies include libpci, CPU vendor/family detection, common monitor interfaces, and timing helpers. Integration role is one plugin among the `cpupower monitor` backends registered via `idle_monitors.def`. Risks: hard-coded PCI slot/function assumptions are family-specific, counts are 32-bit and overflow after the documented window, and NBP1 is a boolean-style special case rather than a residency counter.

## `sources/bpf-next/tools/power/cpupower/utils/idle_monitor/cpuidle_sysfs.c`
Implements a generic sysfs-backed idle monitor named `Idle_Stats`. It snapshots `cpuidle_state_time()` per CPU/state and computes percentages over elapsed wall-clock time; it also normalizes some driver-specific state names (`NHM-`, `SNB-`, `ATM-`, POWER stop names). Dependencies are the cpuidle API, scheduler `sched_getcpu`, shared timing helpers, and the monitor framework. Integration role is the fallback monitor that works without root or MSR/PCI support. Risks: assumes all CPUs expose the same number of states, uses dynamic allocation sized by runtime `cpu_count`, and percentage quality depends on sysfs time accounting precision.

## `sources/bpf-next/tools/power/cpupower/utils/idle_monitor/cpupower-monitor.c`
Core implementation of `cpupower monitor`. It registers available monitor plugins, parses `-l/-i/-m/-c`, optionally forks a target command, performs interval measurement, and renders a tabular per-topology result view. Important symbols are `all_monitors`, `monitors[]`, `timespec_diff_us`, `parse_monitor_param`, `list_monitors`, `fork_it`, `do_interval_measure`, and the header/result printers. Dependencies include topology APIs, monitor plugins, bitmask CPU selection, root capability checks, and global CPU info. Integration role is the main orchestrator of hardware idle/residency monitors. Risks: topology semantics are only partly generalized, output formatting assumes narrow state names, and plugin correctness is trusted rather than strongly validated.

## `sources/bpf-next/tools/power/cpupower/utils/idle_monitor/cpupower-monitor.h`
Defines the monitor plugin ABI. Important types are `enum power_range_e`, `cstate_t` (either percentage or raw count provider), and `struct cpuidle_monitor` with register/start/stop/unregister callbacks plus flags like `needs_root`. It also provides `timespec_diff_us`, `print_overflow_err`, and an inline `bind_cpu`. Integration role is the contract shared by all monitor plugins and the dispatcher. Risks: interface is simple but loosely typed; plugins must self-manage allocation, per-CPU validity, and overflow behavior correctly.

## `sources/bpf-next/tools/power/cpupower/utils/idle_monitor/hsw_ext_idle.c`
Intel Haswell-extended package idle monitor for `PC8/PC9/PC10`. It reads specific residency MSRs and divides deltas by TSC delta to compute percentages. Dependencies are x86 MSR access, Intel vendor/family/model detection, and the shared monitor ABI. Integration role is a specialized plugin activated only for family 6 model `0x45`. Risks: extremely model-specific, so coverage is intentionally narrow; validity is tracked per CPU but any MSR read failure drops output to error markers.

## `sources/bpf-next/tools/power/cpupower/utils/idle_monitor/idle_monitors.def`
Compile-time registry list for monitor plugins. On x86 it includes AMD Fam14h, Nehalem, SandyBridge, HaswellExtended, Mperf, and RAPL; `cpuidle_sysfs` is always present. Integration role is as the source of truth included by both declaration and registration code. Study note: adding a new monitor requires wiring it here plus providing a `*_monitor` symbol.

## `sources/bpf-next/tools/power/cpupower/utils/idle_monitor/idle_monitors.h`
Header that converts `idle_monitors.def` into extern declarations. It exposes each monitor object and the `all_monitors[]` array consumed by `cpupower-monitor.c`. Integration role is lightweight preprocessor-based registry plumbing. Risk is mostly maintenance: declaration and implementation names must remain conventionally aligned.

## `sources/bpf-next/tools/power/cpupower/utils/idle_monitor/mperf_monitor.c`
Implements the APERF/MPERF-based monitor that reports `C0`, `Cx`, and average frequency. Important logic includes `get_aperf_mperf`, `init_maxfreq_mode`, TSC-versus-sysfs max-frequency inference, optional AMD RDPRU fast path, and per-CPU scheduling via `bind_cpu`. Dependencies are MSR access, cpufreq hardware limits, CPU capability bits, and the monitor framework. Integration role is a high-value generic x86 monitor because it estimates active residency and average frequency independently of cpuidle stats. Risks: correctness depends on TSC invariance or fallback max-frequency accuracy, division by `mperf_diff` needs trusting hardware behavior, and AMD per-CPU binding affects measurement overhead.

## `sources/bpf-next/tools/power/cpupower/utils/idle_monitor/nhm_idle.c`
Implements an Intel Nehalem-style monitor for core/package `C3/C6` residency. It snapshots four MSRs plus TSC, then renders percentages from delta ratios. Dependencies are invariant TSC + APERF capability checks and generic monitor infrastructure. Integration role is one of the legacy Intel package/core C-state plugins. Risks: registration is broad for Intel systems with needed caps, but the model gating is much looser than in later plugins, so feature availability is assumed from MSR access success.

## `sources/bpf-next/tools/power/cpupower/utils/idle_monitor/rapl_monitor.c`
Implements a powercap/RAPL monitor plugin that exposes energy deltas as monitor counters. It discovers zones via `powercap_init_zones`/`powercap_walk_zones`, records only zones advertising `energy_uj`, and returns delta microjoules through `rapl_get_count_uj`. Dependencies are the powercap library header/API and the shared monitor framework. Integration role is to let `cpupower monitor` display energy-domain counters alongside idle counters. Risks: current code prints zone names/return codes during registration, suggesting leftover debug output; there is no unregister/free path shown here; counter-wrap handling is only noted as TODO.

## `sources/bpf-next/tools/power/cpupower/utils/idle_monitor/snb_idle.c`
Implements Intel Sandy Bridge / Ivy Bridge / Haswell-family package/core residency monitoring for `C7`, `PC2`, and `PC7`. Structure mirrors other MSR-based plugins: read counters, compare against TSC, compute percentages. Dependencies are Intel family/model detection, MSR access, and monitor ABI wiring. Integration role is the common Intel package/core idle monitor for mid-generation systems. Risks: model whitelist is explicit and easy to stale; any unsupported MSR access degrades to invalid per-CPU output.

## `sources/bpf-next/tools/power/cpupower/utils/powercap-info.c`
Implements `cpupower powercap-info`, currently read-only despite the presence of a stub `cmd_cap_set`. Important logic is `powercap_show`, which reads the driver name, enabled state, builds the zone tree, and prints each zone via `powercap_print_one_zone`. Dependencies are the `powercap.h` API and shared i18n helpers. Integration role is the user-facing introspection tool for powercap domain hierarchy and capabilities. Risks: `--all` sets a global `powercap_show_all` flag but no visible code uses it, so the option is presently inert.

## `sources/bpf-next/tools/power/cpupower/utils/version-gen.sh`
Build helper script that derives a cpupower version from Git or from the top-level kernel `Makefile`. Key behavior: prefer `git describe`, append `-dirty` when index differs, normalize `-` to `.`, otherwise assemble `VERSION.PATCHLEVEL.SUBLEVEL.EXTRAVERSION`. Integration role is build-time metadata generation for packaging/version strings. Risks: assumes repository layout relative to `tools/power/cpupower/` and uses shell `eval` on grep output from `Makefile`.

## `sources/bpf-next/tools/power/pm-graph/Makefile`
Installation-only Makefile for pm-graph. It installs Python scripts, config files, man pages, and symlinked entrypoints under `$(LIBDIR)/pm-graph` and `$(BINDIR)`. Integration role is packaging/distribution rather than compilation; `all` intentionally does nothing. Risks: uninstall recursively removes installed contents by glob and assumes exclusive ownership of those directories, and symlink targets are relative filesystem paths.

## `sources/bpf-next/tools/power/pm-graph/bootgraph.py`
Python tool that captures or reprocesses boot dmesg/ftrace data into an HTML boot timeline. Key components are `SystemValues` (runtime/config container extending `sleepgraph` support code), `Data` (parsed boot actions/callgraphs), `parseKernelLog`, `parseTraceLog`, `retrieveLogs`, `createBootGraph`, plus reboot/cron/grub helpers for automated capture. Dependencies are heavy on the unseen `sleepgraph.py` module (`aslib`), Linux boot logs, ftrace, cron, and grub tooling. Integration role is a specialized pm-graph frontend for boot-time analysis up to userspace init start. Risks: powerful reboot/grub/cron mutations are performed directly, parser logic is regex-driven and log-format-sensitive, and HTML generation is bespoke rather than templated.

## `sources/bpf-next/tools/power/pm-graph/config/custom-timeline-functions.cfg`
Advanced pm-graph config showing how to override built-in timeline and dev-timeline probe lists. Important settings enable `dev` mode, disable default timeline function sets, and define x86_64-specific kprobe formatting entries for suspend/resume and device-centric functions. Integration role is as a user-supplied function-annotation layer for `sleepgraph.py`. Risks: entries are architecture/register-layout-specific, so misuse can silently produce bad labels or missing probe data.

## `sources/bpf-next/tools/power/pm-graph/config/example.cfg`
Generic example config for suspend-to-RAM tests. It documents the broad pm-graph option surface: mode, output naming, rtcwake, logs, sync, process/dev/callgraph display, multi-run/x2 timing, filtering, and trace options. Integration role is both a runnable preset and a reference schema for `sleepgraph.py` config parsing. Study note: this file is useful as the canonical vocabulary for other preset configs.

## `sources/bpf-next/tools/power/pm-graph/config/freeze-callgraph.cfg`
Preset for freeze-mode (`S2`) capture with full callgraphs enabled. Important knobs are `mode: freeze`, `callgraph: true`, `mindev: 1`, `mincg: 1`, and `timeprec: 6`. Integration role is a high-detail diagnostic profile trading size/perf for trace fidelity. Risk is explicitly documented: output is very large.

## `sources/bpf-next/tools/power/pm-graph/config/freeze-dev.cfg`
Preset for freeze-mode with device/source-call visibility (`dev: true`) but no full callgraph. It keeps more moderate output volume while surfacing kernel thread and function timeline entries. Integration role is a developer-oriented middle ground between basic and full-callgraph capture. Risk: `mindev: 1` filters out short events, so some brief latency contributors will be hidden.

## `sources/bpf-next/tools/power/pm-graph/config/freeze.cfg`
Baseline freeze-mode preset. It keeps most advanced/debug features off and sets a standard output-dir naming pattern. Integration role is the simplest S2 test configuration. Study note: compare this with `freeze-dev.cfg` and `freeze-callgraph.cfg` to see how pm-graph tiers observability.

## `sources/bpf-next/tools/power/pm-graph/config/standby-callgraph.cfg`
Preset for standby (`S1`) testing with callgraphs enabled. Key configuration parallels the freeze/suspend callgraph profiles but changes `mode: standby`. Integration role is a high-detail diagnostic profile for shallow sleep states. Risk is the same as other callgraph presets: large artifacts and higher tracing overhead.

## `sources/bpf-next/tools/power/pm-graph/config/standby-dev.cfg`
Standby-mode preset with `dev: true` and callgraph disabled. It favors visible function/device annotations without the full callgraph size explosion. Integration role is developer-focused S1 troubleshooting. Study note: the preset family is structurally consistent, so differences are mainly `mode`, output naming, and detail toggles.

## `sources/bpf-next/tools/power/pm-graph/config/standby.cfg`
Baseline standby preset. It keeps minimal tracing and is suitable for normal S1 timeline capture. Integration role is the low-overhead default for standby analysis. Risk: with `mindev: 0.001`, extremely short events may still be omitted from practical visual interpretation even if not filtered hard.

## `sources/bpf-next/tools/power/pm-graph/config/suspend-callgraph.cfg`
Suspend-to-RAM (`mem`) preset with full callgraph and `maxdepth: 5`. Important options make this the most detailed S3 profile in the visible set. Integration role is deep debugging for long or unexpected suspend paths. Risks are large trace size and higher tracing perturbation; this profile intentionally optimizes diagnosis over minimal observer effect.

## `sources/bpf-next/tools/power/pm-graph/config/suspend-dev.cfg`
Suspend-to-RAM dev preset, enabling function-call overlays without full callgraph. It is tuned for readable developer timelines with millisecond precision and `mindev: 1`. Integration role is a common interactive debugging preset. Risk: filtering short devices and disabling callgraph can hide root-cause detail for microsecond-scale stalls.

## `sources/bpf-next/tools/power/pm-graph/config/suspend-x2-proc.cfg`
Special S3 preset for back-to-back suspend/resume tests with user-process display. Key settings are `proc: true`, `x2: true`, 1-second delays before/between/after runs, and dev/callgraph disabled. Integration role is comparative stability/performance analysis across consecutive suspend cycles. Risks: multi-phase timing is more complex to interpret, and added delays intentionally alter total elapsed behavior.

## `sources/bpf-next/tools/power/pm-graph/config/suspend.cfg`
Baseline suspend-to-RAM preset. It captures a standard S3 run with minimal extra tracing and a conventional output naming pattern. Integration role is the default general-purpose pm-graph configuration. Study note: it mirrors the structure of the other mode presets, reinforcing the config schema.

## `sources/bpf-next/tools/power/pm-graph/install_latest_from_github.sh`
Convenience installer that clones upstream pm-graph into a temp dir and runs `sudo make install`. Important steps are `mktemp`, `git clone`, sanity check for `sleepgraph.py`, install, version print, and cleanup. Integration role is external bootstrap rather than part of normal builds. Risks: uses plain `http` GitHub URL, executes `sudo make install`, performs minimal error handling, and installs “latest” without pinning a revision.
