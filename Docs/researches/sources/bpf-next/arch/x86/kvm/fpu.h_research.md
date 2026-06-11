# Research: sources/bpf-next/arch/x86/kvm/fpu.h

Source group: `group-000934-04382dee8f05`
Grouped report: `Docs/researches/groups/group-000934-04382dee8f05_research.md`

## `sources/bpf-next/arch/x86/kvm/fpu.h`

- Purpose: low-level helpers for temporarily borrowing host FPU/SIMD state and reading/writing MMX/XMM/YMM registers during emulation.
- Important symbols:
  - SIMD typedefs and helpers: `sse128_t`, `avx256_t`, lane extract/build macros (`sse128_lo`, `sse128_l0`, etc.).
  - Raw register accessors: `_kvm_read/_write_{avx,sse,mmx}_reg()` use inline assembly and direct register-number switch statements.
  - Locking/wrappers: `kvm_fpu_get()`, `kvm_fpu_put()` guard host FPU state via `fpregs_lock()`, `switch_fpu_return()`, and consistency assertions.
  - Safe public wrappers: `kvm_read/write_{avx,sse,mmx}_reg()` acquire/release FPU ownership around raw access.
- Dependencies/configuration:
  - Depends on `<asm/fpu/api.h>` and x86 SIMD register availability; XMM8-15/YMM8-15 cases are compiled only under `CONFIG_X86_64`.
- Integration role:
  - Used by the emulator when instructions operate on MMX/SSE/AVX register operands and when host inline asm must inspect or modify guest vector state.
- Risks:
  - Direct register access is architecture/compiler sensitive; misuse outside the guarded `kvm_fpu_get()/put()` window would corrupt host state.
  - Switch-based register selection hard-fails with `BUG()` for invalid indices, so callers must already have validated operand decoding.
  - These helpers assume the surrounding code has already enforced feature/CR/XCR legality; they do not perform policy checks themselves.
- Study notes:
  - This file is intentionally small and mechanical; the key concept is separation between raw asm accessors and FPU-state-safe wrapper helpers.
