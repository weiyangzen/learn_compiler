# Research: sources/bpf-next/kernel/bpf/trampoline.c

Source group: `group-003906-cddbd45d4567`
Grouped report: `Docs/researches/groups/group-003906-cddbd45d4567_research.md`

## `sources/bpf-next/kernel/bpf/trampoline.c`
- Purpose: core implementation of BPF trampolines for fentry/fexit/fmod_ret/freplace/LSM attachment, including trampoline lookup, image generation, ftrace/direct-call registration, lifetime management, and runtime enter/exit helpers.
- Important symbols/configuration: global trampoline hash tables keyed by attach target/key; `bpf_trampoline_get/put`; `bpf_trampoline_link_prog/unlink_prog`; image lifecycle `bpf_tramp_image_alloc/free/put`; direct ftrace helpers behind `CONFIG_DYNAMIC_FTRACE_WITH_DIRECT_CALLS`; arch hooks `arch_prepare_bpf_trampoline`, `arch_bpf_trampoline_size`, `arch_alloc/free/protect_bpf_trampoline`.
- Attachment model: a trampoline owns a target function model/address plus per-kind prog lists (`BPF_TRAMP_FENTRY`, `FEXIT`, `MODIFY_RETURN`, `REPLACE`, `FSESSION`). Updating the active set regenerates a new executable trampoline image, atomically patches fentry/direct-call plumbing, and retires the old image through layered RCU/percpu-ref teardown.
- Dependencies/integration: tightly coupled to ftrace, BTF attach-target resolution, perf kallsyms exposure, JIT executable memory, BPF verifier program types, LSM, and tracing link logic in `syscall.c`. `bpf_prog_has_trampoline()` and `bpf_attach_type_to_tramp()` define which program kinds flow through this backend.
- Runtime helpers: `bpf_trampoline_enter()/exit()` select the correct entry/exit discipline for normal, sleepable, recursive-protected, or LSM-cgroup programs, handling run-context installation, recursion accounting, RCU flavor, migration disable, and optional runtime stats.
- Special integration: includes cgroup LSM shim support, where synthetic shim programs are attached into trampolines to bridge cgroup attachment semantics.
- Risks: very high complexity around executable patching and lifetime. Safety depends on the multi-stage teardown comments being correct: patch away fexit paths, wait through RCU/RCU Tasks/percpu-ref, then free text. Direct ftrace `-EAGAIN` retry logic for shared `IPMODIFY` is another subtle edge.
- Study notes: read in three passes: lookup/storage, image generation/update, then runtime enter/exit. The many comments around `bpf_tramp_image_put()` and `bpf_trampoline_update()` are essential design documentation, not just commentary.
