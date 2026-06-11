# Research: sources/bpf-next/kernel/trace/Makefile

Source group: `group-003941-87a14728a8f9`
Grouped report: `Docs/researches/groups/group-003941-87a14728a8f9_research.md`

## `sources/bpf-next/kernel/trace/Makefile`
- Purpose: Build rules for the tracing subsystem, including anti-recursion instrumentation policy, per-object flag overrides, object selection by Kconfig, and a symbol-allowlist check for `simple_ring_buffer`.
- Important symbols/configuration:
  - `ccflags-remove-$(CONFIG_FUNCTION_TRACER) += $(CC_FLAGS_FTRACE)`: prevents tracing the tracer by default.
  - `KCSAN_SANITIZE := n` under `CONFIG_FUNCTION_TRACER`: avoids instrumentation-induced recursion.
  - Per-object opt-ins for self-tracing via `CFLAGS_*.o = $(CC_FLAGS_FTRACE)`.
  - `KBUILD_CFLAGS += -DDISABLE_BRANCH_PROFILING` when `CONFIG_TRACING_BRANCHES`.
  - Object lists keyed by config, e.g. `obj-$(CONFIG_TRACING) += trace.o`, `obj-$(CONFIG_BPF_EVENTS) += bpf_trace.o`, `obj-$(CONFIG_RETHOOK) += rethook.o`.
  - `UNDEFINED_ALLOWLIST` and `%.o.checked` rule: post-link `nm -u` guard for `simple_ring_buffer`.
- Dependencies/configuration:
  - Mirrors `Kconfig` closely; object inclusion is entirely config-driven.
  - Uses kernel build machinery features like `always-*`, per-file sanitizer toggles, and `if_changed`.
- Integration role:
  - This is the concrete mapping from tracing Kconfig selections to compiled objects and special compiler behavior.
  - The undefined-symbol check is ABI/tooling relevant for `simple_ring_buffer`, especially because it is shared with pKVM-like restricted environments.
- Risks:
  - Tracing/sanitizer/profiling interactions are delicate; incorrect flag changes can introduce recursion or noisy coverage data in hot paths.
  - The allowlist shell pipeline is brittle by nature; symbol naming changes in toolchains/sanitizers may require updates here.
  - `trace_selftest_dynamic.o` is explicitly re-instrumented, which is unusual and easy to miss during debugging.
- Study notes:
  - This file is useful when a runtime feature seems “missing”: it shows whether the code is actually built under the current config.
  - The `simple_ring_buffer` checked-target logic is one of the few nontrivial build-time enforcement mechanisms here.
