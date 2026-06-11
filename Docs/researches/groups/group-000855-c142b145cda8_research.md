## `sources/bpf-next/arch/powerpc/xmon/ppc.h`
Purpose: shared opcode/operand metadata schema for PowerPC disassembly/assembly, adapted from binutils/GDB tables and consumed by xmon’s disassembler-facing code.

Important symbols/configuration: `struct powerpc_opcode`, `struct powerpc_operand`, `struct powerpc_macro`; CPU feature bitmasks like `PPC_OPCODE_POWER8`, `PPC_OPCODE_VLE`, `PPC_OPCODE_VSX3`; operand flags like `PPC_OPERAND_SIGNED`, `PPC_OPERAND_OPTIONAL`, `PPC_OPERAND_RELATIVE`; helpers `PPC_OP()`, `VLE_OP()`, `ppc_optional_operand_value()`.

Dependencies/integration: declares external opcode/operand/macro tables, so this header is interface-only; depends on `uint64_t` and on downstream code to provide insert/extract callbacks and actual tables.

Risks: bitmask namespace is dense and historical; consumers must respect `PPC_OPSHIFT_INV`, optional-operand hacks, and VLE width differences or decode/encode logic can silently mis-handle instructions.

Study notes: this is the type system behind PowerPC instruction decoding, not the tables themselves; useful to understand xmon’s instruction dumping and any PowerPC disassembler glue.

## `sources/bpf-next/arch/powerpc/xmon/spr_access.S`
Purpose: implements generic runtime SPR read/write helpers that can access any SPR number by indirect branch through generated tables.

Important symbols/configuration: exported `xmon_mfspr()` and `xmon_mtspr()`; common dispatcher `xmon_mxspr`; `.Lmfspr_table` and `.Lmtspr_table` each emit 1024 `mfspr`/`mtspr` stubs via `.rept`.

Dependencies/integration: used by `xmon.c` `read_spr()`/`write_spr()` to safely probe arbitrary SPRs while fault-catching is active; depends on PowerPC assembly helpers from `ppc_asm.h`.

Risks: indexing masks SPR to 10 bits, so only 0..1023 are representable; relies on trapping invalid/unimplemented SPR accesses rather than prevalidation; table size is large but simple.

Study notes: this is a classic code-generation trick to bypass the immediate-operand requirement of `mfspr/mtspr`.

## `sources/bpf-next/arch/powerpc/xmon/xmon.c`
Purpose: full PowerPC xmon monitor/debugger implementation: entry handling, SMP coordination, breakpoints, memory/register inspection, symbol lookup, tracing/log dumping, reboot/halt hooks, and lockdown/read-only policy.

Important symbols/configuration: core state `in_xmon`, `xmon_on`, `xmon_is_ro`; breakpoint model `struct bpt`, `bpts[]`, `dabr[]`, `iabr`, `bpinstr`; SMP ownership/gating via `cpus_in_xmon`, `xmon_owner`, `xmon_gate`, `xmon_taken`; command loop `cmds()` and many subcommands; safe faultable access via `setjmp/longjmp`, `catch_memory_errors`, `catch_spr_faults`; hook installation through `xmon_init()` and early param `xmon=`.

Dependencies/integration: tied deeply into kernel debug infrastructure (`__debugger*` hooks, sysrq, debugfs), PowerPC register/MMU/breakpoint helpers, kallsyms, RTAS/OPAL/XIVE, hw breakpoints, tracing, paca, page tables, and architecture-specific instruction helpers (`ppc_inst_*`, `emulate_step()`, `patch_instruction()`).

Risks: highly privileged debugger code with many architecture and config branches; correctness depends on careful breakpoint patching, prefixed-instruction handling, exception recursion handling, and SMP ownership. Read-only mode and lockdown reduce risk but many commands can still inspect fragile state. Fault containment uses nonlocal jumps, which is hard to reason about.

Study notes: key execution path is `xmon()` -> `xmon_core()`. For breakpoint behavior, study `insert_bpts()/remove_bpts()`, `xmon_bpt()`, and `in_breakpoint_table()`. For operator surface, `help_string` and `cmds()` are the authoritative command map.

## `sources/bpf-next/arch/powerpc/xmon/xmon_bpts.S`
Purpose: reserves the backing storage for xmon software breakpoint trampolines.

Important symbols/configuration: global `bpt_table`; alignment `.align 6` to 64-byte boundary because prefixed instructions cannot cross 64-byte boundaries; size `NBPTS * BPT_SIZE`.

Dependencies/integration: layout constants come from `xmon_bpts.h`; `xmon.c` maps logical breakpoints onto slices of this table and patches original instructions plus trap instructions into it.

Risks: alignment is correctness-critical for prefixed PowerPC instructions; any mismatch with `BPT_SIZE`/`NBPTS` breaks breakpoint indexing.

Study notes: tiny file, but central to how xmon single-steps patched instructions safely.

## `sources/bpf-next/arch/powerpc/xmon/xmon_bpts.h`
Purpose: shared breakpoint-table constants between C and assembly.

Important symbols/configuration: `NBPTS` = 256; `BPT_SIZE = sizeof(ppc_inst_t) * 2`; `BPT_WORDS`; external `bpt_table[]`.

Dependencies/integration: used by `xmon_bpts.S` for storage size and by `xmon.c` for table indexing, offset math, and breakpoint trampolines.

Risks: assumes two instruction slots per breakpoint trampoline; that assumption is baked into address calculations and offset handling.

Study notes: `BPT_SIZE` drives `in_breakpoint_table()` math in `xmon.c`.

## `sources/bpf-next/arch/riscv/Kbuild`
Purpose: top-level RISC-V arch build directory list.

Important symbols/configuration: always builds `kernel/ mm/ net/ errata/`; conditionally adds `crypto/`, `kvm/`, `purgatory/`; exposes `boot` only as `subdir-` for cleaning.

Dependencies/integration: consumed by kbuild to recurse into RISC-V arch components.

Risks: low; main effect is inclusion/exclusion of subtrees based on config.

Study notes: this is the coarse build graph root for the RISC-V arch subtree.

## `sources/bpf-next/arch/riscv/Kconfig`
Purpose: primary RISC-V architecture configuration definition for Linux: ISA width, MMU, SMP, toolchain capabilities, platform portability, optional ISA extensions, boot options, ACPI/EFI, relocatability, and many arch capability selects.

Important symbols/configuration: core arch symbol `RISCV`; width selectors `ARCH_RV32I`/`ARCH_RV64I`; code model `CMODEL_MEDLOW`/`MEDANY`; many toolchain probes (`TOOLCHAIN_HAS_*`, `AS_HAS_OPTION_ARCH`, `TOOLCHAIN_NEEDS_EXPLICIT_ZICSR_ZIFENCEI`); runtime-detected ISA enablement configs like `RISCV_ISA_V`, `ZABHA`, `ZACAS`, `SVPBMT`, `SVNAPOT`, `ZICBOM`; security/boot configs such as `RELOCATABLE`, `RANDOMIZE_BASE`, `RISCV_USER_CFI`, `EFI`, `BUILTIN_DTB`.

Dependencies/integration: drives Makefile ISA strings, feature patching, errata, crypto acceleration prerequisites, MMU model, ACPI/NUMA support, and boot image behavior. Many `select` lines advertise architecture support into generic kernel subsystems.

Risks: large config surface with heavy coupling to toolchain features and runtime alternatives. Some options intentionally trade portability for performance (`NONPORTABLE`, unaligned access assumptions, compressed ISA, vector ISA). Toolchain version gates are ABI/build-critical.

Study notes: for build behavior, pair this with `arch/riscv/Makefile`; for runtime patching, pair with `alternative-macros.h` and errata files.

## `sources/bpf-next/arch/riscv/Kconfig.debug`
Purpose: delegates RISC-V debug Kconfig to kernel self-test/debug submenu.

Important symbols/configuration: single `source "arch/riscv/kernel/tests/Kconfig.debug"`.

Dependencies/integration: extends debug menu via another file not shown here.

Risks: none in this file; behavior depends entirely on sourced Kconfig.

Study notes: this is just a hook point.

## `sources/bpf-next/arch/riscv/Makefile`
Purpose: architecture-specific compile/link rules, ISA string construction, boot target definitions, VDSO preparation, and install/help targets for RISC-V kernels.

Important symbols/configuration: `LDFLAGS_vmlinux` with `-z norelro`, PIE/relocatable handling, dynamic ftrace patchable-entry flags, ABI selection (`-mabi=lp64`/`ilp32`), `BITS`, `UTS_MACHINE`, `riscv-march-*` composition, `KBUILD_BASE_ISA`, `CC_FLAGS_FPU`, `-mno-save-restore`, `-mstrict-align`, stack protector TLS prepare rule, `KBUILD_IMAGE`, `BOOT_TARGETS`, `vdso_prepare`.

Dependencies/integration: tightly coupled to `Kconfig`; prepares flags for C/asm/Rust, boot image naming consumed by `boot/Makefile`, and VDSO builds under `arch/riscv/kernel/*vdso*`.

Risks: ISA-string rewriting is subtle, especially around `F/D/V`, `zicsr/zifencei`, and toolchain-specific extension support. Early/relocatable code has special constraints. Wrong flags here can produce non-bootable binaries or mismatched runtime assumptions.

Study notes: if debugging build/ABI issues, start here; `KBUILD_BASE_ISA` is especially important because C and asm intentionally get different `-march` strings.

## `sources/bpf-next/arch/riscv/boot/Makefile`
Purpose: boot artifact builder for raw `Image`, compressed variants, simple loader binary, XIP image, and EFI zboot integration.

Important symbols/configuration: `OBJCOPYFLAGS_Image`, `loader.bin`, `xipImage`; targets `Image`, `Image.*`, `loader`, `loader.bin`; `EFI_ZBOOT_PAYLOAD`, `EFI_ZBOOT_BFD_TARGET`, `EFI_ZBOOT_MACH_TYPE`; includes `Makefile.zboot`.

Dependencies/integration: turns `vmlinux` into bootable artifacts; `loader.S` embeds `Image`; `loader.lds` controls placement.

Risks: binary-generation steps strip notes/comments and rely on objcopy/linker behavior; `loader` is minimalist and assumes payload-only packaging.

Study notes: useful when tracing how `make Image*` differs from `vmlinux`.

## `sources/bpf-next/arch/riscv/boot/dts/Makefile`
Purpose: top-level DTS subtree enumeration for RISC-V platforms.

Important symbols/configuration: `subdir-y` entries for vendor/platform families such as `allwinner`, `sifive`, `sophgo`, `starfive`, `thead`.

Dependencies/integration: kbuild recurses into each subdirectory Makefile to collect DTB targets.

Risks: none beyond omitting/misplacing platform subdirs.

Study notes: this is a manifest, not a DT source.

## `sources/bpf-next/arch/riscv/boot/dts/allwinner/Makefile`
Purpose: lists Allwinner D1/D1s DTBs gated by `CONFIG_ARCH_SUNXI`.

Important symbols/configuration: multiple `sun20i-d1*` and `sun20i-d1s*` `.dtb` outputs.

Dependencies/integration: consumed by DT build system when `ARCH_SUNXI` is enabled.

Risks: purely declarative; naming/version suffixes like `v3.14` matter for exact board variants.

Study notes: indicates active supported boards but no binding logic itself.

## `sources/bpf-next/arch/riscv/boot/dts/andes/Makefile`
Purpose: Andes DTB list.

Important symbols/configuration: `qilai-voyager.dtb` under `CONFIG_ARCH_ANDES`.

Dependencies/integration: board selection for Andes platform builds.

Risks: none in-file.

Study notes: single-board family here.

## `sources/bpf-next/arch/riscv/boot/dts/anlogic/Makefile`
Purpose: Anlogic DTB list.

Important symbols/configuration: `dr1v90-mlkpai-fs01.dtb` under `CONFIG_ARCH_ANLOGIC`.

Dependencies/integration: board selection only.

Risks: none in-file.

Study notes: purely build manifest.

## `sources/bpf-next/arch/riscv/boot/dts/canaan/Makefile`
Purpose: Canaan/K210 DTB list.

Important symbols/configuration: `canaan_kd233`, `k210_generic`, several Sipeed boards under `CONFIG_ARCH_CANAAN`.

Dependencies/integration: selects generated DTBs for Canaan-based builds.

Risks: none in-file.

Study notes: includes both generic SoC and concrete board variants.

## `sources/bpf-next/arch/riscv/boot/dts/eswin/Makefile`
Purpose: Eswin DTB list.

Important symbols/configuration: `eic7700-hifive-premier-p550.dtb` under `CONFIG_ARCH_ESWIN`.

Dependencies/integration: build manifest only.

Risks: none in-file.

Study notes: single DTB currently.

## `sources/bpf-next/arch/riscv/boot/dts/microchip/Makefile`
Purpose: Microchip PolarFire SoC and related board DTB list.

Important symbols/configuration: several `mpfs-*` DTBs plus `pic64gx-curiosity-kit.dtb` under `CONFIG_ARCH_MICROCHIP`.

Dependencies/integration: build manifest only.

Risks: none in-file.

Study notes: notable mix of evaluation and product board variants.

## `sources/bpf-next/arch/riscv/boot/dts/renesas/Makefile`
Purpose: Renesas RISC-V DTB list.

Important symbols/configuration: `r9a07g043f01-smarc.dtb` gated by `CONFIG_ARCH_R9A07G043`.

Dependencies/integration: build manifest only.

Risks: none in-file.

Study notes: single platform entry.

## `sources/bpf-next/arch/riscv/boot/dts/sifive/Makefile`
Purpose: SiFive DTB list.

Important symbols/configuration: `hifive-unleashed-a00.dtb` and `hifive-unmatched-a00.dtb` under `CONFIG_ARCH_SIFIVE`.

Dependencies/integration: build manifest only.

Risks: none in-file.

Study notes: uses line continuation for multiple outputs.

## `sources/bpf-next/arch/riscv/boot/dts/sophgo/Makefile`
Purpose: Sophgo DTB list.

Important symbols/configuration: CV18xx and SG20xx/SG204x board DTBs under `CONFIG_ARCH_SOPHGO`.

Dependencies/integration: build manifest; related headers in same subtree provide reset IDs for DTS use.

Risks: none in-file.

Study notes: spans multiple Sophgo SoC families.

## `sources/bpf-next/arch/riscv/boot/dts/sophgo/cv18xx-reset.h`
Purpose: DT binding-style reset ID constants for Sophgo CV18xx-family blocks.

Important symbols/configuration: sequential `RST_*` IDs for media, I/O, timers, watchdogs, CPU cores/systems, including high-numbered `AUTOCLEAR_*` and CPU reset entries.

Dependencies/integration: intended for DTS/DTSI reset controller references; naming suggests stable binding contract.

Risks: numeric IDs are ABI-like for DT consumers; renumbering would break bindings. Guard macro lacks trailing `_H`, but still prevents double inclusion.

Study notes: split between peripheral resets (<~100) and CPU/system reset domains (256+ and 288+).

## `sources/bpf-next/arch/riscv/boot/dts/sophgo/sg2044-reset.h`
Purpose: reset ID constants for Sophgo SG2044 DT bindings.

Important symbols/configuration: `RST_*` definitions cover AP subsystem, DMA, timers, GPIO/I2C/UART/SPI, DDR channels, cluster/scalar/tensor subsystem pieces, security engine, mailboxes, interrupt controllers.

Dependencies/integration: DTS-side numeric interface to the reset controller.

Risks: same ABI stability concern as other DT binding headers; domain naming is dense and topology-specific.

Study notes: IDs reflect a large tiled/multi-cluster SoC; useful for mapping reset topology even without DTS files.

## `sources/bpf-next/arch/riscv/boot/dts/spacemit/Makefile`
Purpose: Spacemit DTB list.

Important symbols/configuration: several `k1-*` and `k3-*` DTBs under `CONFIG_ARCH_SPACEMIT`.

Dependencies/integration: build manifest only.

Risks: none in-file.

Study notes: indicates both K1 and K3 platform support.

## `sources/bpf-next/arch/riscv/boot/dts/starfive/Makefile`
Purpose: StarFive DTB list plus DTC overlay metadata.

Important symbols/configuration: `DTC_FLAGS_* := -@` for overlay-capable boards; DTBs for JH7100 and JH7110 boards under `CONFIG_ARCH_STARFIVE`.

Dependencies/integration: overlay flags affect generated DTB symbol sections; board list drives DT build outputs.

Risks: forgetting `-@` would break overlay workflows for marked boards.

Study notes: this is one of the few DTS Makefiles with nontrivial per-target flags.

## `sources/bpf-next/arch/riscv/boot/dts/starfive/jh7110-pinfunc.h`
Purpose: large pinmux binding header encoding JH7110 GPIO/pin function selections and signal IDs.

Important symbols/configuration: packers `GPIOMUX()` and `PINMUX()` define bit layout; long enumerations of `GPOUT_*`, `GPOEN_*`, `GPI_*` for system and always-on IOMUX domains.

Dependencies/integration: intended for DTS pinctrl nodes/macros; the encoded fields match hardware mux register format.

Risks: this is effectively ABI for DT sources. Misusing `dout/doen/din/function/gpio` packing silently misconfigures pins. Numeric values are hardware-specific and extensive.

Study notes: understand the header comment first; the macros compress multiple mux dimensions into one cell value.

## `sources/bpf-next/arch/riscv/boot/dts/tenstorrent/Makefile`
Purpose: Tenstorrent DTB list.

Important symbols/configuration: `blackhole-card.dtb` under `CONFIG_ARCH_TENSTORRENT`.

Dependencies/integration: build manifest only.

Risks: none in-file.

Study notes: single target.

## `sources/bpf-next/arch/riscv/boot/dts/thead/Makefile`
Purpose: T-Head DTB list.

Important symbols/configuration: `th1520-lichee-pi-4a.dtb` and `th1520-beaglev-ahead.dtb` under `CONFIG_ARCH_THEAD`.

Dependencies/integration: build manifest only.

Risks: none in-file.

Study notes: multiple DTBs are listed on one line.

## `sources/bpf-next/arch/riscv/boot/install.sh`
Purpose: `make install` helper for RISC-V kernel images and `System.map`.

Important symbols/configuration: chooses install basename `vmlinuz` for `Image.*`/`vmlinuz.efi`, else `vmlinux`; rotates existing files to `.old`; copies kernel image via `cat` and `System.map` via `cp`.

Dependencies/integration: invoked by generic install target with args `(version, image, System.map, install path)`.

Risks: unquoted `$4/$base-$1` and `$2`/`$3` are shell-fragile with spaces; intentionally simple and destructive only via rename/overwrite semantics.

Study notes: no bootloader integration here, just filesystem placement.

## `sources/bpf-next/arch/riscv/boot/loader.S`
Purpose: trivial payload wrapper that embeds raw `arch/riscv/boot/Image` into a `.payload` section and exports `_start`.

Important symbols/configuration: `_start`; `.incbin "arch/riscv/boot/Image"`.

Dependencies/integration: linked with `loader.lds` into `loader`/`loader.bin`, mainly for M-mode/board-specific packaging.

Risks: assumes the image file exists at build time and that execution environment treats payload start as entry.

Study notes: no setup code at all; it is pure binary inclusion.

## `sources/bpf-next/arch/riscv/boot/loader.lds.S`
Purpose: linker script for the minimalist boot loader payload image.

Important symbols/configuration: `OUTPUT_ARCH(riscv)`, `ENTRY(_start)`, location counter `. = KERNEL_LINK_ADDR`, single `.payload` section aligned to 8 bytes.

Dependencies/integration: uses `KERNEL_LINK_ADDR` from included asm headers; places the `loader.S` payload at the kernel link address.

Risks: no extra sections or relocation handling; correctness depends on the payload being usable exactly at `KERNEL_LINK_ADDR`.

Study notes: extremely minimal linker script, useful when tracing `loader.bin` layout.

## `sources/bpf-next/arch/riscv/crypto/Kconfig`
Purpose: Kconfig for RISC-V vector-crypto accelerated AES and SM4 algorithms.

Important symbols/configuration: `CRYPTO_AES_RISCV64` depends on 64-bit, vector-crypto-capable toolchain, and efficient vector unaligned access; `CRYPTO_SM4_RISCV64` has similar gating. AES selects `CRYPTO_LIB_AES`/`CRYPTO_SKCIPHER`; SM4 selects `CRYPTO_ALGAPI`/`CRYPTO_SM4`.

Dependencies/integration: pairs with `crypto/Makefile` and runtime ISA checks in glue code; build-time dependencies intentionally narrower than runtime extension checks.

Risks: assumes vector crypto and efficient vector unaligned accesses are worthwhile/available; unsupported toolchains prevent build.

Study notes: build-time enablement does not imply runtime registration; runtime still probes extensions.

## `sources/bpf-next/arch/riscv/crypto/Makefile`
Purpose: object composition for accelerated AES and SM4 modules.

Important symbols/configuration: `aes-riscv64.o` is a multi-object composite of glue and three assembly implementations; `sm4-riscv64.o` combines glue plus one assembly file.

Dependencies/integration: driven by `CONFIG_CRYPTO_AES_RISCV64` and `CONFIG_CRYPTO_SM4_RISCV64`.

Risks: link composition assumes symbol boundaries and feature partitioning across the assembly objects.

Study notes: useful map of which assembly file implements which AES mode family.

## `sources/bpf-next/arch/riscv/crypto/aes-macros.S`
Purpose: reusable vector-AES macro library shared by the RISC-V AES assembly files.

Important symbols/configuration: `aes_begin` loads round keys and branches by key length; `aes_encrypt`, `aes_decrypt`, `aes_crypt` emit round instruction sequences for 128/192/256-bit keys. Assumes RV64 + V + `Zvkned`.

Dependencies/integration: included by all AES assembly backends; expects Linux `crypto_aes_ctx` round-key layout, including key length stored at offset 480 when `key_len` operand omitted.

Risks: hard-coded register usage (`v1-v15`, `t0/t1`) and key-layout assumptions couple it tightly to kernel AES context ABI. Any context layout change breaks assembly.

Study notes: this file captures most common AES round structure; reading it first makes the mode-specific assembly much easier.

## `sources/bpf-next/arch/riscv/crypto/aes-riscv64-glue.c`
Purpose: Linux crypto API glue for RISC-V vector-AES implementations of ECB/CBC/CTS/CTR/XTS.

Important symbols/configuration: `riscv64_aes_setkey()` deliberately reuses generic `aes_expandkey()`; per-mode wrappers use `skcipher_walk_virt()` and bracket assembly calls with `kernel_vector_begin()/end()`. XTS has custom context `struct riscv64_aes_xts_ctx` and runtime support check `riscv64_aes_xts_supported()`.

Dependencies/integration: depends on vector/SIMD availability, crypto skcipher walk helpers, generic AES/XTS helpers, and assembly entry points exported by the `.S` files. Module init registers algorithms only when runtime ISA probes pass (`ZVKNED`, `ZVKB`, `ZVBB`, `ZVKG`, `vlen >= 128`, plus XTS `< 2048`).

Risks: scatterlist walking and ciphertext-stealing fallback logic are subtle; CTR has explicit 32-bit counter overflow split logic; XTS supports incremental calls but handles tail blocks specially. Runtime registration can differ from build-time inclusion.

Study notes: this is the control-plane file; use it to understand algorithm names, priorities, crypto API contracts, and the exact circumstances each assembly backend is used.

## `sources/bpf-next/arch/riscv/crypto/aes-riscv64-zvkned-zvbb-zvkg.S`
Purpose: vectorized AES-XTS encrypt/decrypt backend using `Zvkned` plus `Zvbb`/`Zvkg`.

Important symbols/configuration: `xts_init` precomputes tweak sequences via `vgmul` in bit-reversed representation; `load_x`; `__aes_xts_crypt` handles main loop plus ciphertext stealing; exported `aes_xts_encrypt_zvkned_zvbb_zvkg` and decrypt counterpart.

Dependencies/integration: uses `aes-macros.S`; assumes VLEN `>=128 && <2048`; input `tweak` already contains encrypted IV from glue code, and is updated for incremental processing.

Risks: implementation depends on GHASH-field multiplication with per-byte bit reversal, fixed vector register conventions, and explicit handling of RISC-V vector `vl` behavior to keep tweak multipliers valid. The `<2048` limit is enforced in C because `1 << N` logic uses 64-bit intermediates.

Study notes: this is the most complex AES backend here; the comments around tweak generation and `vl` stabilization are the key design points.

## `sources/bpf-next/arch/riscv/crypto/aes-riscv64-zvkned-zvkb.S`
Purpose: vectorized AES-CTR backend using `Zvkned` plus `Zvkb`.

Important symbols/configuration: `aes_ctr32_crypt` constructs per-block counters in vectors, byte-reverses the low counter word for big-endian CTR semantics, encrypts generated counter blocks, XORs keystream, and writes back updated IV.

Dependencies/integration: called only from CTR glue; relies on `aes_begin` for round keys and on glue code to split at 32-bit counter overflow boundaries the assembly does not handle internally.

Risks: correctness depends on endian handling of the final 32-bit word and on caller honoring counter-overflow contract. Uses vector masks and fixed layout assumptions about 128-bit IV blocks.

Study notes: the `0x88` mask and `vrev8` operations explain how big-endian CTR is layered on little-endian vector arithmetic.

## `sources/bpf-next/arch/riscv/crypto/aes-riscv64-zvkned.S`
Purpose: vectorized AES ECB/CBC/CBC-CTS backend using only `Zvkned`.

Important symbols/configuration: exported `aes_ecb_encrypt/decrypt_zvkned`, `aes_cbc_encrypt/decrypt_zvkned`, `aes_cbc_cts_crypt_zvkned`; macros `aes_ecb_crypt`, `aes_cbc_encrypt`, `aes_cbc_decrypt`, and complex CTS encrypt/decrypt paths.

Dependencies/integration: shared macro file for rounds; called by glue code for block modes. CBC decrypt uses vectorized parallel decrypt with shifted previous-ciphertext vectors; CTS function takes boolean `enc`.

Risks: CTS code is delicate, especially single-block and partial-tail cases, plus in-place operation ordering. CBC decrypt fixes last blocks differently for block-aligned vs non-aligned cases.

Study notes: comments document the CS3 ciphertext-stealing formulas; those are the right anchor when verifying behavior.

## `sources/bpf-next/arch/riscv/crypto/sm4-riscv64-glue.c`
Purpose: Linux crypto API glue for RISC-V accelerated SM4 single-block cipher.

Important symbols/configuration: `riscv64_sm4_setkey()` uses vector path when `crypto_simd_usable()`, else generic `sm4_expandkey`; encrypt/decrypt similarly choose vector or scalar fallback; registers one `crypto_alg` named `sm4`.

Dependencies/integration: depends on vector/SIMD helpers, generic SM4 code, and assembly entry points `sm4_expandkey_zvksed_zvkb` / `sm4_crypt_zvksed_zvkb`.

Risks: unlike AES skcipher modes, this is `CRYPTO_ALG_TYPE_CIPHER`, so single-block fallback behavior matters more. Runtime gating requires `ZVKSED`, `ZVKB`, and `vlen >= 128`.

Study notes: simpler than AES glue; main interest is its graceful fallback strategy.

## `sources/bpf-next/arch/riscv/crypto/sm4-riscv64-zvksed-zvkb.S`
Purpose: vectorized SM4 key expansion and single-block encrypt/decrypt backend.

Important symbols/configuration: exported `sm4_expandkey_zvksed_zvkb` and `sm4_crypt_zvksed_zvkb`; uses `vsm4k.vi` to derive round keys eight groups at a time and stores encrypt/decrypt schedules in forward/reverse order; `FAMILY_KEY` constant in `.rodata`.

Dependencies/integration: called from SM4 glue; assumes RV64 + V + `Zvksed` + `Zvkb`.

Risks: hard-coded family key and endian transforms via `vrev8`; reverse-order storage for decryption keys is ABI-relevant to caller expectations.

Study notes: `sm4_crypt_zvksed_zvkb` emits only one block operation, matching the cipher API registration.

## `sources/bpf-next/arch/riscv/errata/Makefile`
Purpose: top-level build rules for RISC-V errata handling, including special early-boot compile constraints.

Important symbols/configuration: under `CONFIG_RELOCATABLE`, forces `-fno-pie -mcmodel=medany`; disables fortify for `RISCV_ALTERNATIVE_EARLY`; recurses into `andes/`, `mips/`, `sifive/`, `thead/` by config.

Dependencies/integration: tied to alternative patching framework and early boot environment before GOT/setup is available.

Risks: compile flags here are boot-critical; wrong PIC/fortify behavior can break early alternative parsing/patching.

Study notes: this file explains why errata objects diverge from normal arch-wide PIE policy.

## `sources/bpf-next/arch/riscv/errata/andes/Makefile`
Purpose: Andes errata object build rules.

Important symbols/configuration: optionally sets `CFLAGS_errata.o := -mcmodel=medany` for early alternatives; builds `errata.o`.

Dependencies/integration: complements top-level errata flags for Andes-specific handler.

Risks: minimal; compile model matters only for early patching safety.

Study notes: standard per-vendor errata build stanza.

## `sources/bpf-next/arch/riscv/errata/andes/errata.c`
Purpose: Andes errata hook, currently focused on AX45MP IOCP/CMO workaround detection through SBI.

Important symbols/configuration: identifies affected core via `ANDES_AX45MP_MARCHID` and `ANDES_AX45MP_MIMPID`; SBI extension IDs `ANDES_SBI_EXT_ANDES` and `ANDES_SBI_EXT_IOCP_SW_WORKAROUND`; `errata_probe_iocp()` conditionally sets `riscv_cbom_block_size = 1` and calls `riscv_noncoherent_supported()`.

Dependencies/integration: plugged into alternative framework via `andes_errata_patch_func()`, but does not patch instructions yet; relies on SBI, cacheflush/text patching headers, and vendor extension infrastructure.

Risks: uses a `static bool done`, so detection is one-shot; assumes SBI reports workaround applicability correctly. Setting block size to `1` is a workaround signal, not a real cache block geometry.

Study notes: despite the patch hook name, this file is currently more about platform capability/workaround discovery than text patching.

## `sources/bpf-next/arch/riscv/errata/mips/Makefile`
Purpose: MIPS-vendor RISC-V errata object build rules.

Important symbols/configuration: optional `-mcmodel=medany` for early alternatives; builds `errata.o`.

Dependencies/integration: standard errata vendor subtree.

Risks: minimal.

Study notes: mirrors Andes layout.

## `sources/bpf-next/arch/riscv/errata/mips/errata.c`
Purpose: MIPS vendor errata patcher, currently for a pause-opcode workaround on CPUs exposing `XMIPSEXECTL`.

Important symbols/configuration: `errata_probe_pause()`, `mips_errata_probe()`, `mips_errata_patch_func()`; uses `ERRATA_MIPS_P8700_PAUSE_OPCODE`, `MIPS_VENDOR_ID`, `riscv_isa_vendor_extension_available()`.

Dependencies/integration: walks `struct alt_entry` range and patches matching entries with `patch_text_nosync()` under `text_mutex`, skipping early-boot stage.

Risks: condition `if (cpu_req_errata && tmp)` looks suspiciously broad; it checks both are nonzero, not `cpu_req_errata & tmp`, so any nonzero errata set would patch every alternative entry encountered. Within visible code, that is the main correctness risk.

Study notes: this file is small enough that the alternative selection logic should be reviewed line-by-line.

## `sources/bpf-next/arch/riscv/errata/sifive/Makefile`
Purpose: SiFive errata build rules.

Important symbols/configuration: conditionally builds `errata_cip_453.o`; always builds `errata.o`.

Dependencies/integration: splits generic SiFive errata dispatcher from a separate assembly trap workaround object.

Risks: object presence depends on config for CIP-453.

Study notes: one of the few errata trees with a dedicated assembly patch payload.

## `sources/bpf-next/arch/riscv/errata/sifive/errata.c`
Purpose: SiFive errata detection and alternative patch application for known core issues such as CIP-453 and CIP-1200.

Important symbols/configuration: `struct errata_info_t`; checkers `errata_cip_453_check_func()` and `errata_cip_1200_check_func()`; `errata_list[]`; `sifive_errata_probe()` and `sifive_errata_patch_func()`. CIP-1200 additionally sets `tlb_flush_all_threshold = 0` under MMU.

Dependencies/integration: uses vendor alternative entries with `SIFIVE_VENDOR_ID`; patches with `patch_text_nosync()` under `text_mutex`, skipping early boot.

Risks: errata matching is based on hard-coded `marchid`/`mimpid` windows; patching assumes alt metadata is correct. The warning path is advisory only.

Study notes: unlike Andes, this file actively patches alternatives based on per-CPU errata bitmap.

## `sources/bpf-next/arch/riscv/errata/sifive/errata_cip_453.S`
Purpose: replacement trap handlers for SiFive CIP-453 that sign-extend bad addresses before dispatching to normal fault handlers.

Important symbols/configuration: macro `ADD_SIGN_EXT`; exported `sifive_cip_453_page_fault_trp` and `sifive_cip_453_insn_fault_trp`; chooses `do_page_fault` or `do_trap_unknown` depending on `CONFIG_MMU`.

Dependencies/integration: intended to be installed via the SiFive alternative/errata mechanism; uses pt_regs offsets from `asm-offsets.h`.

Risks: low-level trap code is ABI-sensitive; incorrect sign extension or wrong handler target would corrupt exception handling.

Study notes: the workaround is narrowly targeted: fix `PT_BADADDR`, then tail-jump to the standard trap handler.

## `sources/bpf-next/arch/riscv/errata/thead/Makefile`
Purpose: T-Head errata build rules with extra early-boot instrumentation suppression.

Important symbols/configuration: `-mcmodel=medany` for early alternatives; strips `CC_FLAGS_FTRACE` from `errata.o` when ftrace enabled; disables KASAN sanitization when needed; builds `errata.o`.

Dependencies/integration: reflects that T-Head errata code may run extremely early and cannot tolerate some instrumentation.

Risks: compile-flag mismatches here could make early patch code unsafe or recursive.

Study notes: this is the most defensive errata Makefile among the vendor subtrees shown.

## `sources/bpf-next/arch/riscv/errata/thead/errata.c`
Purpose: T-Head vendor errata/workaround handler covering MAE, nonstandard cache management ops, PMU handling, and ghostwrite vulnerability signaling.

Important symbols/configuration: CSR `CSR_TH_SXSTATUS`, bit `SXSTATUS_MAEE`; inline-encoded nonstandard cache op instructions via `THEAD_*` macros and `THEAD_CMO_OP`; cache op callbacks `thead_errata_cache_*`; probe helpers `errata_probe_mae/cmo/pmu/ghostwrite`; main dispatcher `thead_errata_patch_func()`.

Dependencies/integration: integrates with alternatives, cache noncoherency registration, `ghostwrite_set_vulnerable()`, text patching, and early boot icache flush. Some patches are applied by raw `memcpy()` during `RISCV_ALTERNATIVES_EARLY_BOOT` because MMU/text patch helpers are unavailable.

Risks: assumes target c9xx cores report `arch_id` and `impid` as zero, so matching is coarse. Inline `.long` encodings for proprietary cache ops are opaque and correctness-critical. Early-boot self-modifying code must flush icache explicitly.

Study notes: this file mixes “patch alternatives” and “register workaround behavior” patterns; the CMO registration path is as important as the instruction patching path.

## `sources/bpf-next/arch/riscv/include/asm/Kbuild`
Purpose: lists generated syscall headers and generic asm header mappings for the RISC-V arch include tree.

Important symbols/configuration: `syscall-y += syscall_table_32.h syscall_table_64.h`; `generic-y += ...` mapping many headers to generic implementations.

Dependencies/integration: used by header generation/install logic so arch include paths resolve correctly.

Risks: wrong `generic-y` selection would redirect arch headers incorrectly.

Study notes: useful when tracing why a given `asm/*.h` on RISC-V comes from generic code.

## `sources/bpf-next/arch/riscv/include/asm/acenv.h`
Purpose: required ACPICA environment stub for RISC-V.

Important symbols/configuration: only include guard and comment; no declarations.

Dependencies/integration: ACPI core requires this header unconditionally.

Risks: none; intentionally minimal.

Study notes: presence matters more than content.

## `sources/bpf-next/arch/riscv/include/asm/acpi.h`
Purpose: RISC-V ACPI arch interface: CPU ID typing, ACPI map helpers, enable/disable helpers, MADT/RINTC helpers, ISA/CBO parsing hooks, and NUMA hook.

Important symbols/configuration: `phys_cpuid_t`, `PHYS_CPUID_INVALID`, `acpi_os_ioremap`, `disable_acpi()/enable_acpi()`, `cpu_physical_id(cpu)`, `acpi_has_cpu_in_madt()`, `acpi_init_rintc_map()`, `acpi_get_riscv_isa()`, `acpi_get_cbo_block_size()`, `acpi_map_cpus_to_nodes()`.

Dependencies/integration: compiled differently under `CONFIG_ACPI` / `CONFIG_ACPI_NUMA`; connects generic ACPI core to RISC-V hart IDs, MADT RINTC parsing, and cache-block-operation metadata.

Risks: ACPI state is controlled by globals; helper stubs return safe defaults when ACPI is disabled. Real behavior depends on implementation files not shown.

Study notes: this is the public contract for ACPI-RISC-V integration, not the parser implementation.

## `sources/bpf-next/arch/riscv/include/asm/alternative-macros.h`
Purpose: macro framework for encoding vendor-specific alternative instruction patches in asm or inline asm, with compile-time config gating.

Important symbols/configuration: `ALT_ENTRY`, `ALT_NEW_CONTENT`, `ALTERNATIVE_CFG`, `ALTERNATIVE_CFG_2`, public `ALTERNATIVE()` and `ALTERNATIVE_2()`. Under `CONFIG_RISCV_ALTERNATIVE`, emits `.alternative` metadata and replacement instruction subsections; otherwise degrades to original code only.

Dependencies/integration: consumed by vendor errata and cpufeature patch sites; paired with runtime walkers over `struct alt_entry` in errata code.

Risks: length-balancing `.org` directives are delicate; replacements use `.option norvc` and `.option norelax`, so patched instruction sequences must match expected sizing. Mis-sized old/new snippets can corrupt nearby code.

Study notes: this header is the source-level interface to the alternatives system; understanding it clarifies how the errata patchers locate and replace code.
