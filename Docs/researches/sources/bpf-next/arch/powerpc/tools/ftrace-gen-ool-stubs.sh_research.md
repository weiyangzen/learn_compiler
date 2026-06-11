# Research: sources/bpf-next/arch/powerpc/tools/ftrace-gen-ool-stubs.sh

Source group: `group-000854-95799ba161a3`
Grouped report: `Docs/researches/groups/group-000854-95799ba161a3_research.md`

## `sources/bpf-next/arch/powerpc/tools/ftrace-gen-ool-stubs.sh`
- Purpose: inspects `vmlinux.o` relocations in `__patchable_function_entries` and emits assembly reserving out-of-line ftrace trampolines for built-in text and init text.
- Important symbols/config: relocation kind switches between `R_PPC64_ADDR64` and `R_PPC_ADDR32`; computes `num_ool_stubs_total`, `num_ool_stubs_inittext`, `num_ool_stubs_text`, and `num_ool_stubs_text_end`.
- Dependencies: `objdump`, shell arithmetic, and Kbuild-generated inputs. Output assembly defines `ftrace_ool_stub_text_end[_count]` and `ftrace_ool_stub_inittext[_count]`.
- Integration role: bridges compile-time patchable-function metadata into concrete reserved trampoline space used by runtime ftrace.
- Risks: relies on exact section and relocation naming from the toolchain; miscounting would under- or over-reserve stub space.
- Study notes: the split between built-in text and init text matters because built-in text gets a configurable reserve while init text always gets exact space.
