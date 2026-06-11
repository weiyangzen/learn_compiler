# Research: sources/bpf-next/include/linux/kprobes.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/kprobes.h`
- Purpose: major public/internal interface for dynamic kernel probing, including entry probes, return probes, optimized probes, ftrace-backed probes, blacklists, and exception/fault interaction.
- Important symbols/config: `CONFIG_KPROBES` gates the subsystem. Core types are `struct kprobe`, `struct kretprobe`, `struct kretprobe_instance`, `struct optimized_kprobe`, blacklist types, and handler typedefs. Flags capture disabled/gone/optimized/ftrace/function-entry states.
- Integration role: users register probes with `register_kprobe*()` / `register_kretprobe*()`. Architecture code supplies low-level breakpoint instruction handling, slot caches, blacklist logic, and optional optimization/ftrace paths. `kprobe_page_fault()` lets page-fault handling hand faults back to active probes.
- Risks/study notes: this is heavily configuration- and architecture-dependent. There are multiple backend modes (`CONFIG_KRETPROBE_ON_RETHOOK`, `CONFIG_OPTPROBES`, `CONFIG_KPROBES_ON_FTRACE`, `__ARCH_WANT_KPROBES_INSN_SLOT`) that materially change data structures and control flow. Blacklist handling is safety-critical; misuse can recurse into probe machinery or place breakpoints on unsupported text.
