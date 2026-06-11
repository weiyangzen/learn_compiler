# Research: sources/bpf-next/kernel/module/kmod.c

Source group: `group-003922-40f6d4a308d6`
Grouped report: `Docs/researches/groups/group-003922-40f6d4a308d6_research.md`

## `sources/bpf-next/kernel/module/kmod.c`
- Purpose: kernel-side autoload frontend implementing `__request_module()`.
- Important symbols: concurrency limiter `kmod_concurrent_max`, `modprobe_path`, `call_modprobe()`, exported `__request_module()`.
- Behavior: formats module name, enforces `security_kernel_module_request()`, limits concurrent helper invocations with a semaphore and timeout, emits tracepoint `trace_module_request`, optionally deduplicates via `kmod_dup_request_exists_wait()`, and invokes userspace through `call_usermodehelper_exec()`.
- Dependencies/integration: ties together module request sites across the kernel, userspace `modprobe`, trace/events/module, and duplicate-request debug support.
- Risks/study notes: success from `modprobe` does not guarantee the module stayed loaded; callers must re-check service availability. Busy-timeout logic is a recursive-dependency safety valve.
