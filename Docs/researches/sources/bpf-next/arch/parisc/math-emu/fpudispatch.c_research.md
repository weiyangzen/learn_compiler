# Research: sources/bpf-next/arch/parisc/math-emu/fpudispatch.c

Source group: `group-000807-c28a99ab2159`
Grouped report: `Docs/researches/groups/group-000807-c28a99ab2159_research.md`

## `sources/bpf-next/arch/parisc/math-emu/fpudispatch.c`
- Purpose: decodes trapped PA-RISC FP/coproc instructions and routes them to the correct emulation helper; also synthesizes Linux-side FPU type flags and updates comparison status semantics.
- Key symbols/deps: exports `fpudispatch()` and `emfpudispatch()`; private decoders `decode_0c`, `decode_0e`, `decode_06`, `decode_26`, `decode_2e`; depends on `float.h`, Linux kernel headers, `boot_cpu_data`, and many arithmetic helpers such as `sgl_fadd`, `dbl_fdiv`, `sgl_fcmp`, `dbl_fmpyfadd`.
- Integration/risks/study notes: this is the integration hub between trap handling and software FP implementations, with register-index decoding, `fr0` remapping to `fpzeroreg`, class/subop/fmt interpretation, and architecture-specific compare-queue updates in `update_status_cbit`; it contains hardening for malformed instructions, but also many impossible-path `BUG()`s and some special cases worth tracing carefully, especially Timex/Rolex `FMPYCFXT` handling and PA2.0 class-1 subop decoding.
