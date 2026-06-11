# Research: sources/bpf-next/kernel/trace/kprobe_event_gen_test.c

Source group: `group-003943-96d48d22018e`
Grouped report: `Docs/researches/groups/group-003943-96d48d22018e_research.md`

## `sources/bpf-next/kernel/trace/kprobe_event_gen_test.c`

- Purpose: self-contained test module exercising in-kernel dynevent generation for one kprobe and one kretprobe trace event.
- Important symbols/config:
  - Test targets: `gen_kprobe_test`, `gen_kretprobe_test`, both built around `KPROBE_GEN_TEST_FUNC` (`"do_sys_open"`).
  - Arch-specific argument encodings are selected by `CONFIG_X86_*`, `CONFIG_ARM64`, `CONFIG_ARM`, `CONFIG_RISCV`; unsupported arches set args to `NULL`.
  - Main flows: `test_gen_kprobe_cmd()`, `test_gen_kretprobe_cmd()`, `kprobe_event_gen_test_init()`, `kprobe_event_gen_test_exit()`.
  - Uses dynevent APIs: `kprobe_event_cmd_init()`, `kprobe_event_gen_cmd_start()/end()`, `kretprobe_event_gen_cmd_start()/end()`, `kprobe_event_add_fields()`, `kprobe_event_delete()`.
- Dependencies/integration:
  - Depends on trace event core (`trace_get_event_file()`, `trace_put_event_file()`, `trace_array_set_clr_event()`).
  - Loads as a module and leaves enabled trace events visible in the tracing instance until module exit.
- Risks:
  - The second-stage init failure path only cleans up the kretprobe event; the earlier `gen_kprobe_test` event is left active/created if `test_gen_kretprobe_cmd()` fails.
  - Architecture support is partial; unsupported arches pass `NULL` field specs, so this test is not architecture-neutral.
  - The target function name is hard-coded, so it depends on symbol availability under the built kernel.
- Study notes:
  - Good minimal reference for programmatic kprobe-event creation: build command buffer, create event, get `trace_event_file`, enable event, then reverse those steps on teardown.
