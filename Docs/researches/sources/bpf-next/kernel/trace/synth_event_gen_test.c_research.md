# Research: sources/bpf-next/kernel/trace/synth_event_gen_test.c

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/synth_event_gen_test.c`
Purpose/integration: self-test module demonstrating in-kernel synthetic event creation and emission APIs. It creates three synthetic events through different APIs, emits sample instances, then disables and deletes them on unload.  
Symbols/config/deps: exercises `synth_event_gen_cmd_start()/add_field()/end()`, `synth_event_create()`, `trace_get_event_file()`, `trace_array_set_clr_event()`, `synth_event_trace_array()`, `synth_event_trace_start()/add_next_val()/add_val()/trace_end()`, and `synth_event_delete()`. Static globals hold `trace_event_file *` handles for cleanup.  
Risks/study notes: cleanup paths are carefully staged because enabled synthetic events cannot be removed; many test values are string pointers cast to `u64`, so this is API-usage code, not a type-safety example; if init fails mid-sequence, rollback logic disables and deletes already-created events.
