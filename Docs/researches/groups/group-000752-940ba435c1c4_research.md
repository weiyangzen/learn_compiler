## `sources/bpf-next/arch/loongarch/vdso/sigreturn.S`
- Purpose: minimal LoongArch vDSO signal-return trampoline.
- Important symbols/config: `__vdso_rt_sigreturn` is emitted via `SYM_SIGFUNC_START/END`; it loads `a7` with `__NR_rt_sigreturn` and executes `syscall 0`.
- Dependencies: `asm/vdso/vdso.h` for vDSO symbol macros, `uapi/asm/unistd.h` for the syscall number, and LoongArch asm/reg headers for ABI register names and helpers.
- Integration role: provides the kernel-visible vDSO entry used when returning from realtime signal handlers; the linker script later aliases it as `VDSO_sigreturn`.
- Risks/study notes: deliberately no prologue/epilogue or error path; correctness is entirely tied to LoongArch syscall ABI and the exported symbol name.

## `sources/bpf-next/arch/loongarch/vdso/vdso.S`
- Purpose: embeds the built LoongArch vDSO shared object into the kernel image.
- Important symbols/config: page-aligned `vdso_start`/`vdso_end`; `.incbin "arch/loongarch/vdso/vdso.so"` pulls in the final binary blob verbatim.
- Dependencies: `asm/page.h` for `PAGE_SIZE`, `linux/init.h`/`linux/linkage.h` for section/linkage helpers, and the prior build step that produces `vdso.so`.
- Integration role: this is the bridge between the standalone vDSO ELF and the in-kernel image that maps it into userspace.
- Risks/study notes: build-path coupling is strict; page padding affects image size and alignment but is required for mapping boundaries.

## `sources/bpf-next/arch/loongarch/vdso/vdso.lds.S`
- Purpose: linker script defining the LoongArch vDSO ELF layout, exported ABI, and program headers.
- Important symbols/config: places hash/version/note/text/eh-frame/dynamic/rodata sections; defines `PHDRS`; exports version block `LINUX_5.10`; conditionally exports time symbols under `CONFIG_GENERIC_GETTIMEOFDAY`; sets `VDSO_sigreturn = __vdso_rt_sigreturn`.
- Dependencies: `asm/page.h`, generated offsets, and `vdso/datapage.h` for `VDSO_VVAR_SYMS`.
- Integration role: central ABI contract for which vDSO symbols exist, where they live, and how the kernel can find VVAR and sigreturn pieces.
- Risks/study notes: symbol list drift is high impact because userspace and kernel both depend on exact names/versions; `/DISCARD/` removes writable/data sections, so vDSO code must remain effectively read-only and self-contained.

## `sources/bpf-next/arch/loongarch/vdso/vgetcpu.c`
- Purpose: fast userspace `getcpu()` implementation for LoongArch vDSO.
- Important symbols/config: `read_cpu_id()` uses inline asm `rdtime.d` on `CONFIG_64BIT`, else `rdtimel.w`; `__vdso_getcpu()` writes `*cpu` and looks up `vdso_u_arch_data.pdata[cpu_id].node` for `*node`.
- Dependencies: `asm/vdso.h` for `vdso_u_arch_data` and related arch vDSO state.
- Integration role: exposes `__vdso_getcpu`, which is also exported by the linker script as part of the public vDSO ABI.
- Risks/study notes: there is no bounds check before indexing `pdata[cpu_id]`; the function assumes the CPU ID source and kernel-populated per-CPU table are consistent. `unused` is intentionally ignored.

## `sources/bpf-next/arch/loongarch/vdso/vgetrandom-chacha.S`
- Purpose: arch-specific LoongArch ChaCha20 block generator for vDSO `getrandom`, designed to avoid spilling sensitive state to the stack.
- Important symbols/config: `__arch_chacha20_blocks_nostack`; macro `OP_4REG`; explicit register aliases for the 16-word state, counter halves, and constants; 10 loop iterations implement 20 ChaCha rounds; counter is handled as two 32-bit words.
- Dependencies: LoongArch asm helpers from `asm/asm.h`, `asm/regdef.h`, and `linux/linkage.h` for symbol emission and ABI save/restore macros like `REG_S`, `REG_L`, `PTR_ADDI`, `SZREG`, `STACK_ALIGN`.
- Integration role: low-level backend that produces 64-byte blocks for the higher-level vDSO getrandom path.
- Risks/study notes: the code saves `s0-s9` to the stack, but only to satisfy ABI and explicitly avoids spilling key/counter material. A visible precondition is that `a3` (`nblocks`) must be positive; there is no zero-block guard before entering `.Lblock`, so a zero input would still execute one block and then underflow.

## `sources/bpf-next/arch/loongarch/vdso/vgetrandom.c`
- Purpose: thin LoongArch vDSO wrapper for `getrandom`.
- Important symbols/config: `__vdso_getrandom(void *buffer, size_t len, unsigned int flags, void *opaque_state, size_t opaque_len)` returns `__cvdso_getrandom(...)` unchanged.
- Dependencies: only `linux/types.h` is included here; actual work is delegated to external `__cvdso_getrandom`.
- Integration role: arch entrypoint exported by the linker script while reusing common vDSO getrandom logic.
- Risks/study notes: no local validation or translation occurs; behavior, state handling, and any error semantics live entirely in the delegated implementation.

## `sources/bpf-next/arch/loongarch/vdso/vgettimeofday.c`
- Purpose: LoongArch vDSO wrappers for time-related syscalls.
- Important symbols/config: exports `__vdso_clock_gettime`, `__vdso_gettimeofday`, and `__vdso_clock_getres`, each forwarding directly to the corresponding `__cvdso_*` helper.
- Dependencies: `linux/types.h` and `vdso/gettime.h`, which supplies shared vDSO time interfaces and types.
- Integration role: architecture-facing ABI veneer so LoongArch gets standard vDSO time symbols without duplicating core logic.
- Risks/study notes: wrappers are intentionally trivial; ABI naming and the shared helper contracts are the only meaningful moving parts in this file.

## `sources/bpf-next/arch/m68k/68000/Makefile`
- Purpose: build manifest for m68k 68000-core CPU support objects.
- Important symbols/config: always builds `entry.o ints.o timers.o m68328.o head.o`; conditionally adds `romvec.o` under `CONFIG_ROM`; board/platform objects are selected by `CONFIG_DRAGEN2`, `CONFIG_UCSIMM`, and `CONFIG_UCDIMM`.
- Dependencies: Kbuild object-selection semantics and the listed config symbols.
- Integration role: controls which low-level startup/interrupt/timer/platform objects enter the 68000 arch build.
- Risks/study notes: `CONFIG_UCSIMM` and `CONFIG_UCDIMM` both map to `ucsimm.o`, so platform differentiation here depends on that one source file handling both cases.

## `sources/bpf-next/arch/m68k/68000/bootlogo-vz.h`
- Purpose: header-embedded boot logo asset for a `640x480` splash image.
- Important symbols/config: `splash_width`, `splash_height`, and `bootlogo_bits[]`, a 16-byte-aligned raw byte array via `__aligned(16)`.
- Dependencies: `linux/compiler.h` for the alignment attribute; otherwise this is pure data.
- Integration role: provides binary image payload for boot/display code in the 68000 tree.
- Risks/study notes: because this header defines a non-`static`, non-`const` global array, including it in multiple translation units would create multiple-definition risk and writable data footprint. The file is effectively generated asset data, not logic, so the main study value is how the asset is packaged for compilation.
