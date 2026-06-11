# Research: sources/bpftool/include/tools/dis-asm-compat.h

Source group: `group-004683-3d392b24e275`
Grouped report: `Docs/researches/groups/group-004683-3d392b24e275_research.md`

## `sources/bpftool/include/tools/dis-asm-compat.h`
Purpose: compatibility shim over binutils `dis-asm.h` API differences, so callers can initialize disassembly state without scattering version checks.

Important symbols/configuration: if `DISASM_INIT_STYLED` is missing, it locally defines `enum disassembler_style` and `fprintf_styled_ftype`. `fprintf_styled()` is a trivial adapter that ignores style and delegates to `vfprintf()`. `init_disassemble_info_compat()` conditionally calls either the newer four-argument or older three-argument `init_disassemble_info()`.

Dependencies: `stdio.h` and binutils `<dis-asm.h>`. It also relies on varargs support (`va_list`, `va_start`, `va_end`) for the wrapper.

Integration role: isolates binutils-version churn for bpftool disassembly paths, letting higher-level code pass both styled and unstyled printers while staying source-compatible with old and new libopcodes interfaces.

Risks: styled output degrades to plain `fprintf` on older toolchains. The compatibility enum/type is intentionally synthetic, so it only exists to satisfy compilation, not to preserve richer styling semantics. This header is tightly coupled to external binutils API signatures.

Study notes: the main thing to track is the `DISASM_INIT_STYLED` feature test; everything else exists to normalize around it.
