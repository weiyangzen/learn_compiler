# Research: sources/bpf-next/drivers/accessibility/speakup/Kconfig

Source group: `group-001016-6d8136069d74`
Grouped report: `Docs/researches/groups/group-001016-6d8136069d74_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/Kconfig`
- Kconfig menu for the Speakup screen-reader stack, with `SPEAKUP` as the core tristate and a long list of synthesizer backends.
- `SPEAKUP_SERIALIO` is an internal default-on bool gated by ISA/`COMPILE_TEST` and `HAS_IOPORT`; several synth drivers depend on it. `SPEAKUP_SYNTH_DECPC` is explicitly module-only (`depends on m`), which is an important build/runtime constraint documented in help text.
- Integration role is capability selection and policy. Study note: the help text encodes real operational constraints, especially the requirement that at least one synth accompany built-in Speakup and that some backends are not standalone.
