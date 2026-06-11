## `sources/bpf-next/tools/arch/x86/include/asm/cpufeatures.h`
- Master x86 feature/bug bit catalog for tools-side consumers. `NCAPINTS`/`NBUGINTS` size the bitspace; `X86_FEATURE_*` entries are grouped by CPUID leaf/word; `X86_BUG_*` entries extend the namespace after `NCAPINTS*32`.
- Comments encode user-visible behavior: quoted strings become `/proc/cpuinfo` names, and synthetic/Linux-defined flags coexist with raw hardware flags. Integration points are broad: alternative patching, CPU capability checks, feature-name generation, and tooling that must match kernel numbering exactly. Risk is index stability: adding/reordering bits changes ABI-like numeric contracts and the file explicitly requires keeping `kernel/cpu/cpuid-deps.c` in sync.

## `sources/bpf-next/tools/arch/x86/include/asm/emulate_prefix.h`
- Defines two synthetic instruction byte sequences, `__XEN_EMULATE_PREFIX` and `__KVM_EMULATE_PREFIX`, both starting with `ud2` plus ASCII tags.
- These prefixes are consumed by the instruction decoder to detect hypervisor-requested emulation markers without consulting external metadata. Risk/study point: the comment notes the KVM form is not a clean whole-instruction encoding, so downstream decoders must treat it as a special escape, not ordinary opcode flow.

## `sources/bpf-next/tools/arch/x86/include/asm/inat.h`
- Declares the x86 instruction-attribute encoding used by the decoder and generated opcode tables. Important pieces are prefix IDs (`INAT_PFX_*`), bitfield layout (`INAT_*_OFFS/BITS/MASK`), attribute flags (`INAT_MODRM`, `INAT_FORCE64`, `INAT_VEXONLY`, `INAT_EVEXONLY`, etc.), and lookup APIs like `inat_get_opcode_attribute()`.
- Depends on `inat_types.h`; integrates with generated `inat-tables.c` and `insn.c`. The inline helpers are the supported interface because the underlying bit layout is explicitly unstable. Study this file together with the AWK generator and `lib/inat.c`; risk is bypassing helpers and hard-coding raw masks.

## `sources/bpf-next/tools/arch/x86/include/asm/inat_types.h`
- Minimal type layer for the instruction-attribute system: `insn_attr_t`, `insn_byte_t`, `insn_value_t`.
- Shared by attribute tables and the decoder, keeping tools-side code independent of kernel typedefs. No logic here; the main study value is that all higher layers assume `insn_attr_t` is a plain `unsigned int`.

## `sources/bpf-next/tools/arch/x86/include/asm/insn.h`
- Public instruction-decoder interface and decoded representation. `struct insn` stores prefixes/REX/VEX/opcode/ModRM/SIB/displacement/immediates plus mode/length state; macros decode ModRM/SIB/REX/VEX/XOP fields; exported functions cover staged decode (`insn_get_prefixes()` through `insn_get_length()` and `insn_decode()`).
- Depends on `asm/byteorder.h` and `inat.h`; endianness changes `struct insn_field` behavior so `value` and `bytes[]` stay coherent. Integration role is a shared parse API for x86 tools/library code. Risks: staged decode means many fields are lazy-populated behind `got` flags, prefix storage only keeps four tracked bytes, and unions alias immediates/moffsets, so consumers must respect decode ordering and semantics.

## `sources/bpf-next/tools/arch/x86/include/asm/io.h`
- Provides tools-side x86 MMIO helpers via inline asm: `readb/readw/readl`, relaxed/raw variants, matching writes, and 64-bit `readq/writeq` on `__x86_64__`. `iosubmit_cmds512()` repeatedly issues `movdir64b()` in 64-byte units.
- Depends on `linux/compiler.h`, `linux/types.h`, `special_insns.h`, and finally `asm-generic/io.h`. Integration role is giving userspace tools/kernel-adjacent code a familiar x86 MMIO surface. Risks: ordering comes only from `"memory"` clobbers on the non-relaxed forms, `iosubmit_cmds512()` requires CPU support and 64-byte alignment, and the helper explicitly does not imply a post-write barrier.

## `sources/bpf-next/tools/arch/x86/include/asm/msr-index.h`
- Large constant catalog of MSR indices and bit definitions for x86 architectural, Intel-, and AMD-specific registers. Key clusters include EFER, speculation-control MSRs, PEBS/PT/LBR/perf counters, PAT/MTRR, CET, VMX/SVM/SEV/TDX, thermal/power, and many family-specific AMD registers.
- Depends on `linux/bits.h`; this is tooling-facing hardware ABI data used by perf/virtualization/inspection code. Risk is semantic drift: many bits are architecture contracts, some are synthesized-for-guests or policy masks, and names/comments are often the only documentation visible in code. Best studied by subsystem group rather than linearly.

## `sources/bpf-next/tools/arch/x86/include/asm/nops.h`
- Defines canonical multi-byte NOP byte sequences for 32-bit and 64-bit x86, with `_ASM_BYTES()` forms like `ASM_NOP1`..`ASM_NOP11` and `ASM_NOP_MAX`.
- Depends on `asm/asm.h`; integrates with alternative patching and tracing code that needs exact-length padding instructions. Risks: encoding sets differ by `CONFIG_64BIT`, and users must select lengths that match runtime patch sizes exactly.

## `sources/bpf-next/tools/arch/x86/include/asm/orc_types.h`
- Declares ORC unwinder register/type enums and the packed `struct orc_entry` format: stack/base offsets plus compact bitfields for `sp_reg`, `bp_reg`, `type`, and `signal`.
- Depends on `linux/types.h`, `linux/compiler.h`, and `asm/byteorder.h` for bitfield ordering. Integration role is preserving the on-disk/in-memory ORC metadata shape. Risk is ABI sensitivity: the struct is packed and endian-conditional, so field order and widths must remain exact.

## `sources/bpf-next/tools/arch/x86/include/asm/pvclock-abi.h`
- Hypervisor/guest ABI definitions for paravirtual time: `struct pvclock_vcpu_time_info`, `struct pvclock_wall_clock`, and flag bits like `PVCLOCK_TSC_STABLE_BIT`.
- The file is explicit that these structs must not change; both Xen and KVM use them. Main study note is the versioning protocol: writers toggle odd/even version values around updates so readers can validate a consistent snapshot.

## `sources/bpf-next/tools/arch/x86/include/asm/pvclock.h`
- Tools-side/paravirt clock helpers: exported read/resume/touch APIs plus inline read-side protocol helpers `pvclock_read_begin()`, `pvclock_read_retry()`, scaling via `pvclock_scale_delta()`, and cycle conversion in `__pvclock_read_cycles()`.
- Depends on `asm/barrier.h` and `pvclock-abi.h`; `CONFIG_PARAVIRT_CLOCK` gates the CPU0 virtual-address accessor. Risks: correctness depends on the version/retry protocol and the inline asm multiply path is only implemented for `__i386__` and `__x86_64__`. Study `pvclock_scale_delta()` and the memory barriers first.

## `sources/bpf-next/tools/arch/x86/include/asm/rmwcc.h`
- Small asm-goto macro layer for read-modify-write operations which return a condition-code result as C `0/1`. `GEN_UNARY_RMWcc` and `GEN_BINARY_RMWcc` build on `__GEN_RMWcc`.
- Integration role is low-level atomic/bitop-style helpers that want branch-on-cc without materializing flags manually. Risk: these macros assume function context because they contain `return`, and they rely on exact inline-asm constraints and `asm goto` support.

## `sources/bpf-next/tools/arch/x86/include/asm/special_insns.h`
- Wraps the `MOVDIR64B` instruction in `movdir64b(void *dst, const void *src)`, using explicit byte encoding and lvalue memory constraints.
- Integration is direct: `io.h` uses it for `iosubmit_cmds512()`. Risk/study note: the comment documents why both operands must be memory lvalues, and the destination must be 64-byte aligned with runtime CPU support checked elsewhere.

## `sources/bpf-next/tools/arch/x86/include/uapi/asm/bitsperlong.h`
- UAPI compile-time selection of `__BITS_PER_LONG`: 64 for native x86-64, otherwise 32, then includes `asm-generic/bitsperlong.h`.
- Integration role is keeping user-visible architecture word size definitions consistent across native 64-bit, x32/ILP32, and 32-bit builds. Risk is mostly build-configuration sensitivity.

## `sources/bpf-next/tools/arch/x86/include/uapi/asm/errno.h`
- Pure forwarding header to `asm-generic/errno.h`.
- Integration role is namespace compatibility for tools including x86 UAPI errno paths; there is no x86-specific logic here.

## `sources/bpf-next/tools/arch/x86/include/uapi/asm/kvm.h`
- Major x86 KVM userspace ABI header. It defines interrupt vectors, capability markers (`__KVM_HAVE_*`), register/state structs (`kvm_regs`, `kvm_sregs`, `kvm_fpu`, `kvm_xsave`, `kvm_xcrs`), MSR/CPUID exchange structs, vCPU event/debug state, nested VMX/SVM state, Xen HVM attributes, SEV/SNP commands, TDX commands, PMU filtering, and many x86-specific quirks and attribute IDs.
- Depends on Linux UAPI types/macros (`const.h`, `bits.h`, `types.h`, `ioctl.h`, `stddef.h`) and is the contract VMMs use with the kernel. Risk is strict ABI stability: many structs have flexible tails, embedded userspace pointers, packed bitfields, or capability-gated semantics; the `kvm_sync_regs` comment explicitly warns that some data is malicious/untrusted from KVM’s perspective. Best study path is by feature family: base vCPU state, nested virtualization, Xen, SEV/SNP, then TDX.

## `sources/bpf-next/tools/arch/x86/include/uapi/asm/mman.h`
- Tiny UAPI fixup that defines `MAP_32BIT` and then includes `uapi/asm-generic/mman.h`.
- Integration role is making x86-specific mmap constants available to tools. Risk is minimal; this is a thin compatibility shim.

## `sources/bpf-next/tools/arch/x86/include/uapi/asm/perf_regs.h`
- Enumerates x86 register IDs used by perf sample/register APIs. General-purpose registers are contiguous; XMM registers start at bit position 32 and advance by 2 to represent 128-bit width.
- `PERF_REG_EXTENDED_MASK` marks the non-GPR region. Integration role is perf userspace/kernel agreement on register numbering. Risk: consumers must respect the sparse XMM numbering rather than assuming a dense enum.

## `sources/bpf-next/tools/arch/x86/include/uapi/asm/svm.h`
- UAPI constants for AMD SVM exits and SEV-ES/VMGEXIT software exit reasons. It also provides `SVM_EXIT_REASONS` as a macro mapping many numeric exits to printable names.
- Integration role is virtualization tooling and trace/diagnostic code that needs stable exit numbers. Risk: this file visibly depends on vector constants like `DE_VECTOR`/`GP_VECTOR` being available from surrounding x86 headers, so include order/context matters. These numeric codes are hardware/ABI contracts.

## `sources/bpf-next/tools/arch/x86/include/uapi/asm/unistd.h`
- Dispatch header selecting `unistd_32.h`, `unistd_x32.h`, or `unistd_64.h` based on build model, and defines `__X32_SYSCALL_BIT`.
- Integration role is tools-side syscall-number compatibility across x86 ABIs. Study note: the comment explains why `__X32_SYSCALL_BIT` is intentionally typed like an `int`-ish constant.

## `sources/bpf-next/tools/arch/x86/include/uapi/asm/unistd_32.h`
- Defines a small subset of 32-bit syscall numbers (`fork`, `execve`, `getppid`, `futex`, `perf_event_open`, etc.) behind `#ifndef` guards.
- Integration role is tools which only need a limited syscall set without pulling the full kernel-generated table. Risk is incompleteness by design: this is a curated subset, not a full ABI header.

## `sources/bpf-next/tools/arch/x86/include/uapi/asm/unistd_64.h`
- 64-bit counterpart to `unistd_32.h`, again defining a focused subset of syscall numbers.
- Same integration role and risk profile: light-weight tooling support, but not an exhaustive syscall catalog.

## `sources/bpf-next/tools/arch/x86/include/uapi/asm/vmx.h`
- UAPI constants for Intel VMX exit reasons, exit-reason flags, printable name macro tables, and a few abort codes.
- Integration role is KVM/VMX tooling, tracing, and debug output. Risk is straightforward ABI sensitivity: exit numbers and flags must match hardware/kernel expectations exactly.

## `sources/bpf-next/tools/arch/x86/intel_sdsi/Makefile`
- Simple standalone build/install recipe for the `intel_sdsi` userspace tool. It sets `-Wextra`, adds `-O2 -Wall`, and installs into `$(BINDIR)` with a trivial `clean` target.
- Integration role is a self-contained utility build, not tied into a larger library graph. Risk/study point: there is no dependency tracking beyond `intel_sdsi.c`, so changes in external headers are picked up only via recompilation, not explicit make dependencies.

## `sources/bpf-next/tools/arch/x86/intel_sdsi/intel_sdsi.c`
- Standalone admin tool for Intel On Demand / SDSi exposed via auxiliary-device sysfs. Core pieces are packed/binary-mirroring structs (`sdsi_regs`, `state_certificate`, `meter_certificate`, `license_blob_content`), device wrapper `struct sdsi_dev`, command enum, and command handlers for listing devices, reading socket registers, dumping state/meter certificates, and provisioning AKC/CAP blobs.
- Depends on libc/POSIX APIs plus a very specific sysfs layout under `/sys/bus/auxiliary/devices/`. Integration is file-oriented: the tool `chdir()`s into a device directory and reads/writes files like `registers`, `state_certificate`, `meter_certificate`, `provision_akc`, and `provision_cap`.
- Risks/study notes: parsing assumes host endianness/bitfield layout matches the sysfs binary format; validation is partial and mostly size-based; the code changes process CWD repeatedly; `sdsi_create_dev()` opens a directory without a matching `closedir()`, and there is at least one obvious presentation bug (`"On Demand"` printed twice). Good study sequence is `sdsi_create_dev()` -> `sdsi_update_registers()` -> the three command families (info, cert parsing, provisioning).

## `sources/bpf-next/tools/arch/x86/kcpuid/Makefile`
- Build/install rules for `kcpuid`, including `-I../../../include` and installation of both the binary and `cpuid.csv`.
- Integration role is explicit: runtime decoding depends on the CSV metadata file being installed into `$(HWDATADIR)`. Risk is operational rather than code-level: without the CSV, only raw output is useful.

## `sources/bpf-next/tools/arch/x86/kcpuid/kcpuid.c`
- CPUID enumeration and decode tool. It models CPUID hierarchically with `bits_desc`, `reg_desc`, `subleaf`, `cpuid_func`, and `cpuid_range`; gathers raw leaves via `__cpuid_count`; parses `cpuid.csv` into per-register bit descriptions; and prints either raw data or annotated feature/field output.
- Depends on `<cpuid.h>`, libc option parsing, and external CSV metadata. Important behaviors are the hard-coded `has_subleafs()` list, `setup_cpuid_range()` heuristics for subleaf counts, `parse_line()` attaching descriptions to already-probed leaves, and `show_info()` mode selection.
- Risks/study notes: CSV parsing is intentionally simple and format-fragile; supported subleaf enumeration is heuristic rather than universally architectural; descriptions are skipped for unsupported/all-zero leaves; memory is accumulated for process lifetime without teardown. Best studied as probe phase, metadata phase, then render phase.

## `sources/bpf-next/tools/arch/x86/lib/inat.c`
- Thin implementation layer for instruction-attribute lookups against generated tables from `inat-tables.c`.
- Exposes the concrete table-walk logic used by the decoder: primary opcode lookup, last-prefix decoding, escape/group table resolution, and AVX/XOP table selection. Risk is mostly table-shape coupling: bounds checks exist for VEX/XOP map values, but correctness depends on the generator and `inat.h` agreeing on IDs and flag semantics.

## `sources/bpf-next/tools/arch/x86/lib/insn.c`
- Core x86 instruction decoder implementation. It incrementally decodes prefixes, emulate prefixes, REX/REX2, VEX/EVEX/XOP, opcode bytes, ModRM, SIB, displacement, immediates/moffsets, length, and RIP-relative mode into `struct insn`.
- Depends on `inat.h`, `insn.h`, `linux/unaligned.h`, `linux/errno.h`, `linux/kconfig.h`, and `emulate_prefix.h`. Integration role is shared low-level decode infrastructure for x86 tools that need instruction-length or operand inspection without executing code.
- Risks/study notes: truncated buffers return `-ENODATA`, structurally invalid encodings return `-EINVAL`, decode is capped at `MAX_INSN_SIZE`, and several ambiguities are resolved with architecture-specific heuristics (legacy-prefix deduplication, VEX-vs-LES/LDS/BOUND, XOP-vs-`Grp1A`). Study in decode order; each stage mutates `next_byte`, operand/address sizes, and sometimes `attr`.

## `sources/bpf-next/tools/arch/x86/lib/memcpy_64.S`
- 64-bit `memcpy` implementation with runtime alternative patching: if `X86_FEATURE_FSRM` is available, `__memcpy` becomes a short `rep movsb` path; otherwise it jumps to `memcpy_orig`.
- Depends on x86 alternative machinery and `cpufeatures.h`. The fallback uses 32-byte block copies plus size-tiered tail handling, with a direction choice intended to avoid memory false-dependence penalties.
- Risks/study notes: this is `memcpy`, not `memmove`; overlap is not a promised use case even though the fallback can copy backward. The interesting integration point is `ALTERNATIVE`, which makes CPU feature bits directly affect emitted control flow.

## `sources/bpf-next/tools/arch/x86/lib/memset_64.S`
- 64-bit `memset` with the same alternative pattern: `X86_FEATURE_FSRS` enables a compact `rep stosb` fast path, otherwise `memset_orig` does aligned bulk stores and tail loops.
- Depends on alternative patching and the x86 feature catalog. The fallback expands the byte value to a repeated 64-bit pattern, handles alignment, then emits 64-byte, 8-byte, and 1-byte loops.
- Risks/study notes: only 64-bit is implemented here, and the performance behavior is tightly tied to feature detection and alignment. The unused-looking `.Lfinal` label is a minor readability oddity, not functional logic.

## `sources/bpf-next/tools/arch/x86/tools/gen-cpu-feature-names-x86.awk`
- Build-time generator that turns `cpufeatures.h` into a `cpu_feature_names[]` array indexed by feature/bug bit number.
- It matches `#define X86_FEATURE_*` and `#define X86_BUG_*` lines, extracts the parenthesized numeric expression, and emits sparse designated initializers. Risk is format fragility: it assumes macro definitions keep the current textual shape, especially the numeric expression syntax and naming pattern.

## `sources/bpf-next/tools/arch/x86/tools/gen-insn-attr-x86.awk`
- Large build-time parser/generator that transforms `x86-opcode-map.txt` into `inat-tables.c`. It maintains state for escape/group/AVX/XOP tables, converts operand mnemonics into attribute flags, tracks prefix variants, and emits either normal const tables or boot-compressed initialization code.
- Depends on very specific opcode-map syntax and on `inat.h`’s flag/prefix/group model. Important internals are `convert_operands()`, the regex sets for immediates/prefixes/VEX/EVEX/XOP, table printers, and the global array emitters in `END`.
- Risks/study notes: highly regex-driven and intentionally strict, so small format drift in the opcode map can break generation. To understand decoder behavior, study this together with `inat.h` and `lib/inat.c`; this script is where most of the semantic encoding is actually defined.

## `sources/bpf-next/tools/arch/xtensa/include/asm/barrier.h`
- Minimal tools-side barrier shim for Xtensa: `mb()` emits `memw`, `wmb()` aliases `mb()`, and `rmb()` is just `barrier()`.
- Integration role is portability for tools code sharing generic barrier names. Risk is semantic asymmetry: visible code gives read barriers weaker treatment than full memory barriers, which is fine only if matched to the tooling use case.

## `sources/bpf-next/tools/arch/xtensa/include/uapi/asm/mman.h`
- Defines a tools-side set of Xtensa `mmap`/`madvise`/`prot` constants, including placeholders for values missing in native Xtensa UAPI (`MADV_HWPOISON`, `MAP_32BIT`, `MAP_UNINITIALIZED`, etc.).
- Integration role is explicitly “fix it for perf” compatibility. Risk is that some zero-valued or synthetic definitions are compatibility stand-ins, not necessarily full kernel-behavior representations.

## `sources/bpf-next/tools/bootconfig/Makefile`
- Builds the `bootconfig` tool from `main.c`, the real kernel `lib/bootconfig.c`, and a local compatibility header; also runs `test-bootconfig.sh` as part of the default `all`.
- Depends on `../scripts/Makefile.include` and auto-detects `srctree` relative to the tools directory. Integration role is a userland wrapper around kernel bootconfig parsing logic. Risk is external coupling: success depends on source-tree layout and files outside this subset.

## `sources/bpf-next/tools/bootconfig/include/linux/bootconfig.h`
- Userspace compatibility shim so kernel bootconfig code can be compiled in tools/. It provides replacements like `fallthrough`, `WARN_ON`, `unlikely`, local `skip_spaces()`/`strim()`, and no-op `__init`/`__initdata`, then includes the real kernel bootconfig header.
- Integration role is adaptation, not original API definition. Risk is semantic mismatch: these helpers only approximate kernel behavior, so any divergence between this shim and kernel expectations could affect tool-only behavior. Study this as the boundary layer between `tools/` and shared kernel library code.
