## `sources/bpftool/include/linux/stringify.h`
Purpose: tiny preprocessor utility for turning macro values into string literals after macro expansion. The two-step form is the whole point: `__stringify(FOO)` becomes `"bar"` if `FOO` was defined as `bar`.

Important symbols/configuration: `__stringify_1(x...)` performs direct `#x` stringification; `__stringify(x...)` adds the extra expansion layer. The `x...` syntax is a GNU variadic macro style rather than standard `...`.

Dependencies: none beyond the preprocessor.

Integration role: generic header helper likely reused anywhere bpftool-compatible kernel headers need compile-time constants, names, or flags converted into strings for inline assembly, attributes, diagnostics, or generated identifiers.

Risks: portability is slightly tied to GNU-compatible preprocessors because of the `x...` syntax. Behavior is purely textual; it does not validate that the argument is a sensible token sequence.

Study notes: the distinction between one-step and two-step stringification matters whenever the input may itself be a macro.

## `sources/bpftool/include/linux/types.h`
Purpose: provides a reduced Linux-style type layer for bpftool userspace code, bridging standard C types with arch-supplied `asm/*` definitions.

Important symbols/configuration: defines `u64`, `u32`, `u16`, `u8`; declares endian-tagged aliases `__le16/__be16`, `__le32/__be32`, `__le64/__be64`; defines `__aligned_u64` as an 8-byte-aligned 64-bit field if absent; includes a minimal `struct list_head`.

Dependencies: standard headers `stdbool.h`, `stddef.h`, `stdint.h`; architecture-provided `<asm/types.h>` and `<asm/posix_types.h>`. The `u32/u16/u8` typedefs depend on `__u32/__u16/__u8` coming from those asm headers.

Integration role: ABI-facing glue for code that needs kernel-shaped integer and endianness types without pulling full kernel internals. `__aligned_u64` is especially relevant for structure layout compatibility across 32/64-bit userspace boundaries.

Risks: `__bitwise` is defined empty here, so any sparse-style type checking is absent in normal C compilation; endian typedefs are documentation/intent markers only. Arch header availability and correctness are critical. `struct list_head` is just layout, with no helper API in this file.

Study notes: this header is mainly about preserving Linux ABI conventions in userspace-facing tooling, not adding behavior.

## `sources/bpftool/include/tools/dis-asm-compat.h`
Purpose: compatibility shim over binutils `dis-asm.h` API differences, so callers can initialize disassembly state without scattering version checks.

Important symbols/configuration: if `DISASM_INIT_STYLED` is missing, it locally defines `enum disassembler_style` and `fprintf_styled_ftype`. `fprintf_styled()` is a trivial adapter that ignores style and delegates to `vfprintf()`. `init_disassemble_info_compat()` conditionally calls either the newer four-argument or older three-argument `init_disassemble_info()`.

Dependencies: `stdio.h` and binutils `<dis-asm.h>`. It also relies on varargs support (`va_list`, `va_start`, `va_end`) for the wrapper.

Integration role: isolates binutils-version churn for bpftool disassembly paths, letting higher-level code pass both styled and unstyled printers while staying source-compatible with old and new libopcodes interfaces.

Risks: styled output degrades to plain `fprintf` on older toolchains. The compatibility enum/type is intentionally synthetic, so it only exists to satisfy compilation, not to preserve richer styling semantics. This header is tightly coupled to external binutils API signatures.

Study notes: the main thing to track is the `DISASM_INIT_STYLED` feature test; everything else exists to normalize around it.

## `sources/bpftool/include/uapi/asm-generic/bitsperlong.h`
Purpose: defines userspace-visible bit-width constants for `long` and `long long`, with an override path for architectures that need custom handling.

Important symbols/configuration: `__BITS_PER_LONG` is set from compiler builtins `__CHAR_BIT__ * __SIZEOF_LONG__` when available; otherwise it falls back to `32`. `__BITS_PER_LONG_LONG` defaults to `64`. All definitions are guarded so arch-specific headers can predefine them.

Dependencies: preprocessor/compiler-provided macros only.

Integration role: low-level UAPI configuration header for size/layout-sensitive code. Any type, mask, or structure logic that depends on native `long` width can consume these macros.

Risks: the fallback-to-32 path is explicitly conservative and can be wrong for 64-bit userspace unless an architecture override exists. The comments make clear that mixed 32/64-bit architectures must not infer this from kernel config alone.

Study notes: this file is ABI-sensitive despite its size; the key concern is not the macro math but when the generic fallback is safe versus when an arch header must override it.
