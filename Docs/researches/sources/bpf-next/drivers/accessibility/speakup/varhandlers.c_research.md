# Research: sources/bpf-next/drivers/accessibility/speakup/varhandlers.c

Source group: `group-001018-965f294a31f0`
Grouped report: `Docs/researches/groups/group-001018-965f294a31f0_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/varhandlers.c`
- Purpose: Speakup variable registry and mutators. It maps `var_id_t` to metadata, initializes default values, and applies numeric/string/punctuation updates.
- Important symbols: `var_headers[]`, lazily built `var_ptrs[]`, `punc_vars[]`, `speakup_register_var()`, `spk_get_var_header()`, `spk_get_var()`, `spk_set_num_var()`, `spk_set_string_var()`, `spk_set_mask_bits()`.
- Dependencies/integration: bridges global Speakup variables (`spk_spell_delay`, `spk_punc_mask`, `spk_chartab`, string buffers) with per-synth `struct var_t` definitions. Numeric updates may call `synth->synth_adjust()` or emit synth command strings via `synth_printf()`.
- Risks/study notes: initialization is lazy and shared; callers implicitly depend on `speakup_register_var()` having populated `var_ptrs[]`. `spk_set_num_var()` mixes policy, state mutation, and device I/O. `spk_set_string_var()` uses raw `strcpy()`, so correctness depends on external buffer sizing.
