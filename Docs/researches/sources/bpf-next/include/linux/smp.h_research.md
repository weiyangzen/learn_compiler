# Research: sources/bpf-next/include/linux/smp.h

Source group: `group-003812-1e35eff4f3e3`
Grouped report: `Docs/researches/groups/group-003812-1e35eff4f3e3_research.md`

## `sources/bpf-next/include/linux/smp.h`
- **Purpose:** Generic SMP API header for cross-CPU calls, CPU bring-up/shutdown hooks, reschedule IPIs, and stable/unstable CPU ID accessors.
- **Important symbols/configuration:** `smp_call_func_t`, `smp_cond_func_t`, `struct __call_single_data`, `call_single_data_t`, `smp_call_function_single()`, `on_each_cpu*()` variants, `smp_send_reschedule()`, `smp_call_function*()` family, `smp_prepare_cpus()`, `__cpu_up()`, `smp_init()`, `raw_smp_processor_id()`, `smp_processor_id()`, `get_cpu()/put_cpu()`, and panic/crash stop hooks. The header has major `CONFIG_SMP` and `CONFIG_DEBUG_PREEMPT` split behavior.
- **Dependencies:** CPU masks, init, preemption/compiler/thread info, arch SMP hooks, and `smp_types.h`.
- **Integration role:** Defines the common interface that generic kernel code uses to invoke callbacks on remote CPUs or query the current CPU in a correctness-aware way.
- **Risks:** Many APIs require fast non-blocking callbacks and specific interrupt/preemption state. The `smp_processor_id()` rules are explicit; misuse is debug-checked under `CONFIG_DEBUG_PREEMPT`. UP fallbacks are stubs/macros, so code relying on real remote execution semantics must handle `!CONFIG_SMP`.
- **Study notes:** Separate three concepts: remote function calls, CPU hotplug/boot sequencing, and processor ID access rules. The `smp_send_reschedule()` macro also emits IPI trace metadata.
