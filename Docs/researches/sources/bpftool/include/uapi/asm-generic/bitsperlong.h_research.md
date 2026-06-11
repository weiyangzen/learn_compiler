# Research: sources/bpftool/include/uapi/asm-generic/bitsperlong.h

Source group: `group-004683-3d392b24e275`
Grouped report: `Docs/researches/groups/group-004683-3d392b24e275_research.md`

## `sources/bpftool/include/uapi/asm-generic/bitsperlong.h`
Purpose: defines userspace-visible bit-width constants for `long` and `long long`, with an override path for architectures that need custom handling.

Important symbols/configuration: `__BITS_PER_LONG` is set from compiler builtins `__CHAR_BIT__ * __SIZEOF_LONG__` when available; otherwise it falls back to `32`. `__BITS_PER_LONG_LONG` defaults to `64`. All definitions are guarded so arch-specific headers can predefine them.

Dependencies: preprocessor/compiler-provided macros only.

Integration role: low-level UAPI configuration header for size/layout-sensitive code. Any type, mask, or structure logic that depends on native `long` width can consume these macros.

Risks: the fallback-to-32 path is explicitly conservative and can be wrong for 64-bit userspace unless an architecture override exists. The comments make clear that mixed 32/64-bit architectures must not infer this from kernel config alone.

Study notes: this file is ABI-sensitive despite its size; the key concern is not the macro math but when the generic fallback is safe versus when an arch header must override it.
