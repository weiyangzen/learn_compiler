## `sources/bpf-next/arch/x86/coco/sev/core.c`
Purpose: main x86 SEV/SEV-ES/SEV-SNP guest runtime, spanning early GHCB setup, SNP page-state transitions, AP bring-up/teardown, platform-device registration, sysfs exposure, SNP guest messaging, and Secure TSC initialization.

Important symbols/configuration: global negotiated state (`sev_hv_features`, `sev_secrets_pa`, `ghcb_version`, `snp_vmpl`, Secure TSC fields), per-CPU storage (`runtime_data`, `sev_vmsa`), page conversion path (`set_pages_state()`, `snp_set_memory_shared/private()`, `snp_accept_memory()`), AP/VMSA management (`wakeup_cpu_via_vmgexit()`, `snp_set_vmsa()`), GHCB lifecycle (`setup_ghcb()`, `sev_es_init_vc_handling()`), guest request crypto/messaging (`snp_msg_*()`, `snp_send_guest_request()`), and kexec cleanup (`snp_kexec_begin()/finish()`).

Dependencies: GHCB/SVM/SNP/SVSM helpers from `asm/sev.h`, `internal.h`, `vc-shared.c`, `svsm.c`; x86 paging helpers; mem encryption APIs (`set_memory_*`, `early_set_memory_decrypted`); platform core; AES-GCM helper API from `<crypto/gcm.h>`.

Integration role: this is the policy and orchestration layer for AMD confidential guest execution. It bridges low-level GHCB/SVSM protocols to kernel services like CPU startup, EFI mapping, sysfs, guest request drivers (`sev-guest`, `tpm-svsm`), and memory sharing semantics used by generic x86 encrypted-memory hooks.

Risks: many paths assume IRQ discipline and GHCB availability; failures typically terminate the guest. Page-state conversion ordering is subtle (`pvalidate` before/after shared/private transitions), VMSA cleanup leaks pages on failure, and message-sequence handling intentionally disables VMPCK on ambiguous failures to avoid AES-GCM IV reuse.

Study notes: trace boot flow through `setup_ghcb()` -> `sev_es_init_vc_handling()` -> `snp_secure_tsc_*()` and runtime conversion flow through `set_pages_state()` -> `vmgexit_psc()` -> `pvalidate_pages()`. For attestation/messaging, the key logic is `snp_msg_alloc/init()` + `snp_send_guest_request()` + `verify_and_dec_payload()`.

## `sources/bpf-next/arch/x86/coco/sev/internal.h`
Purpose: internal SEV/SNP/SVSM interface contract for the `arch/x86/coco/sev/` subtree.

Important symbols/configuration: `struct sev_es_runtime_data` defines per-CPU GHCB state, backup GHCB for nested `#VC`/NMI cases, and cached `dr7`; `struct ghcb_state` carries temporary backup context; exported per-CPU declarations (`runtime_data`, `sev_vmsa`, `svsm_caa`, `svsm_caa_pa`); helpers for GHCB MSR read/write, SVSM CAA selection, and fatal `pvalidate` termination.

Dependencies: relies on types/constants from `asm/sev.h` and other x86 headers included by consumers; exposes cross-file entry points such as `__sev_get_ghcb()`, `verify_exception_info()`, `svsm_perform_call_protocol()`, and `snp_cpuid_get_table()`.

Integration role: centralizes the non-UAPI shared definitions so `core.c`, `noinstr.c`, `svsm.c`, and `vc-handle.c` can share ABI-sensitive helpers and per-CPU layout.

Risks: `sev_es_runtime_data` layout is ABI-relevant to assembly/noinstr paths, especially `ghcb_page` page alignment and nested-handler semantics. `__pval_terminate()` hard-fails on any unexpected validation result, so callers must supply accurate context.

Study notes: read this first when mapping cross-file dependencies; it tells you which state is global/per-CPU and which helpers are expected to be callable in early boot or `noinstr` contexts.

## `sources/bpf-next/arch/x86/coco/sev/noinstr.c`
Purpose: `noinstr`-safe SEV support for nested exception/NMI handling and protected GHCB acquisition/release.

Important symbols/configuration: `on_vc_stack()`, `__sev_es_ist_enter()/exit()` adjust the VC IST slot when NMI interrupts `#VC` entry; `__sev_es_nmi_complete()` issues `SVM_VMGEXIT_NMI_COMPLETE`; `__sev_get_ghcb()` / `__sev_put_ghcb()` manage per-CPU GHCB ownership and backup/restore for nested `#VC`.

Dependencies: `cpu_entry_area` IST helpers, GHCB helpers from `internal.h`, `sev_cfg.ghcbs_initialized`, `boot_ghcb`, and `VMGEXIT`.

Integration role: this is the core reentrancy/safety layer that makes runtime GHCB usage workable in NMI and nested exception scenarios without instrumentation.

Risks: if both main and backup GHCB are active, the code panics after marking them inactive. Correctness depends on callers disabling interrupts around GHCB ownership and on IST manipulation being perfectly paired.

Study notes: the essential model is “one per-CPU GHCB plus one backup page”; follow the `ghcb_active` and `backup_ghcb_active` state transitions carefully.

## `sources/bpf-next/arch/x86/coco/sev/svsm.c`
Purpose: implements SVSM-backed services for SNP guests, including generic SVSM call transport, SVSM-based `pvalidate`, attestation buffer calls, and vTPM probing/command dispatch.

Important symbols/configuration: early/boot CAA state (`boot_svsm_ca_page`, `boot_svsm_caa_pa`), per-CPU CAA pointers, `svsm_perform_call_protocol()`, `svsm_pval_pages()`, `snp_issue_svsm_attest_req()`, `snp_svsm_vtpm_send_command()`, and `snp_svsm_vtpm_probe()`.

Dependencies: GHCB protocol version (`ghcb_version`), `verify_exception_info()` and exception forwarding, SVSM ABI helpers/macros from `asm/sev.h`, and shared CAA selectors from `internal.h`.

Integration role: provides the alternate privileged-service path when Linux runs under an SVSM at nonzero VMPL. `core.c` switches to this path for page validation and optionally exposes an SVSM-backed TPM platform device.

Risks: call transport retries only on `-EAGAIN`; any mismatched pending/result handling becomes fatal to service availability. `svsm_pval_pages()` stores 2M-size failures for 4K fallback, so buffer/count handling is correctness-critical.

Study notes: compare `svsm_pval_pages()` against `core.c:pval_pages()` to see how SVSM replaces direct `PVALIDATE` execution. The CAA physical/virtual split matters for early boot.

## `sources/bpf-next/arch/x86/coco/sev/vc-handle.c`
Purpose: runtime and early-boot `#VC` exception handling for SEV-ES/SNP, including instruction decode, MMIO/IO/MSR/CPUID emulation, exception reinjection, and user/kernel mode handler entrypoints.

Important symbols/configuration: decode path (`vc_decode_insn()`), safe memory helpers (`vc_read_mem()`, `vc_write_mem()`), MSR special cases (`__vc_handle_msr()` for Secure TSC, Secure AVIC, SVSM CAA), MMIO path (`vc_handle_mmio()` / `vc_do_mmio()`), `vc_handle_exitcode()`, shared raw engine `vc_raw_handle_exception()`, IDT handlers `exc_vmm_communication` for kernel/user, and early handler `handle_vc_boot_ghcb()`.

Dependencies: instruction-decoder helpers from `asm/insn-eval.h`, generic GHCB helpers from `vc-shared.c`, trap handlers (`exc_*`), and per-CPU runtime data from `internal.h`.

Integration role: this is the main SEV exception-emulation engine. It translates intercepted instructions into GHCB hypervisor calls or local emulation and is required for normal operation once `#VC` handling is enabled.

Risks: unsupported or misdecoded exits terminate the guest in kernel mode or SIGBUS user mode. Several paths assume MMIO only from kernel mappings, correct opcode/exit-code pairing, and no unsafe nested faults on VC2/IST stacks.

Study notes: start with `vc_handle_exitcode()` dispatch, then read `vc-shared.c` helpers it depends on. MMIO MOVS handling is intentionally split into read+write to force a resolvable nested `#VC`.

## `sources/bpf-next/arch/x86/coco/sev/vc-shared.c`
Purpose: shared helper implementation for SEV `#VC` handling, reused by boot/runtime builds, covering opcode validation, I/O exit-info encoding, GHCB hypercalls, CPUID handling, protocol negotiation, and GHCB registration.

Important symbols/configuration: `vc_check_opcode_bytes()`, `vc_init_em_ctxt()/vc_finish_insn()`, string-I/O helpers, `vc_handle_ioio()`, `verify_exception_info()`, `sev_es_ghcb_hv_call()`, SNP-aware CPUID path (`vc_handle_cpuid_snp()`/`vc_handle_cpuid()`), `vc_handle_rdtsc()`, `snp_register_ghcb_early()`, and `sev_es_negotiate_protocol()`.

Dependencies: macros and types from SEV/GHCB headers, optional boot build behavior via `__BOOT_COMPRESSED`, and logging hooks overridden by includers (`sev_printk`, `error`).

Integration role: shared transport/emulation substrate for `vc-handle.c` and early boot code. It also finalizes the GHCB ABI handshake with the hypervisor.

Risks: opcode/exit-code mismatch is treated as unsupported, which protects against bad interception context but can hard-stop boot/runtime. CPUID paths depend on valid xcr0/xss handling and on GHCB validity bits after hypercalls.

Study notes: this file is the best place to learn GHCB wire usage. `sev_es_ghcb_hv_call()` plus `verify_exception_info()` define the basic call/return contract.

## `sources/bpf-next/arch/x86/coco/tdx/Makefile`
Purpose: lists the TDX guest object files built into the x86 confidential-computing subtree.

Important symbols/configuration: `obj-y += debug.o tdcall.o tdx.o tdx-shared.o`.

Dependencies: Kbuild object aggregation only.

Integration role: defines the compilation unit boundary for TDX support: debug printers, TDCALL assembly ABI, shared memory acceptance/hypercall helpers, and the main guest runtime.

Risks: none in logic, but object ordering matters when reasoning about where symbols originate.

Study notes: useful as an index into the TDX implementation split.

## `sources/bpf-next/arch/x86/coco/tdx/debug.c`
Purpose: debug printing helpers for TDX TD attributes and TD control bits discovered from TD metadata.

Important symbols/configuration: string tables `tdx_attributes[]` and `tdcs_td_ctls[]`, plus `tdx_dump_attributes()` and `tdx_dump_td_ctls()`.

Dependencies: TDX bit definitions from `asm/tdx.h`, `ARRAY_SIZE()`, and printk.

Integration role: used by `tdx.c:tdx_announce()` to log guest configuration at boot in human-readable form.

Risks: unknown bits are preserved and reported as hexadecimal residue, which is good for forward compatibility; otherwise minimal risk.

Study notes: handy reference for which attribute/control bits the current code knows by name.

## `sources/bpf-next/arch/x86/coco/tdx/tdcall.S`
Purpose: assembly ABI wrappers around TDX module calls using the `TDCALL` instruction.

Important symbols/configuration: exports `__tdcall`, `__tdcall_ret`, and `__tdcall_saved_ret`; all are built from the shared `TDX_MODULE_CALL` macro in `virt/vmx/tdx/tdxcall.S`. The comments specify register ABI: `fn` in `%rdi`, argument struct in `%rsi`, with variants preserving/outputting different register sets.

Dependencies: included shared assembly macro file, Linux linkage macros, and `asm-offsets.h`.

Integration role: lowest-level guest-to-TDX-module call veneer used by higher-level C helpers in `tdx.c` and `tdx-shared.c`.

Risks: ABI drift between `struct tdx_module_args` and the shared assembly macro would be catastrophic. Callers must choose the correct wrapper depending on whether outputs or all saved registers are needed.

Study notes: this file is small because almost all call mechanics are delegated to the shared VMX/TDX macro implementation.

## `sources/bpf-next/arch/x86/coco/tdx/tdx-shared.c`
Purpose: shared TDX helpers for page acceptance and generic TDVMCALL hypercall execution.

Important symbols/configuration: `try_accept_one()`, `tdx_accept_memory()`, and `__tdx_hypercall()`. `tdx_accept_memory()` tries 1G, then 2M, then 4K accepts for pending private pages; `__tdx_hypercall()` standardizes register exposure and returns the TDVMCALL leaf’s status from `r10`.

Dependencies: `asm/tdx.h`, page-level helpers, and the assembly wrappers from `tdcall.S`.

Integration role: supports private-page readiness after shared->private transitions and provides a single place to handle “hypercall mechanism failed” as fatal.

Risks: acceptance falls back by size but returns `false` on any unhandled failure, leaving higher layers to abort. `__tdx_hypercall()` assumes `__tdcall_saved_ret()` failure is unrecoverable and never returns.

Study notes: pair this with `tdx.c:tdx_enc_status_changed()` to understand TDX page-state transitions end to end.

## `sources/bpf-next/arch/x86/coco/tdx/tdx.c`
Purpose: main Intel TDX guest runtime: setup, TDCALL/TDVMCALL wrappers, `#VE` emulation, shared/private conversion hooks, kexec cleanup, and boot-time policy changes.

Important symbols/configuration: wrappers (`tdcall()`, `tdg_vm_rd()/wr()`, `tdx_mcall_get_report0()`, `tdx_mcall_extend_rtmr()`, `tdx_hcall_get_quote()`), policy setup (`disable_sept_ve()`, `reduce_unnecessary_ve()`, `tdx_setup()`, `tdx_early_init()`), `#VE` handlers (`tdx_get_ve_info()`, `tdx_handle_virt_exception()`, `handle_mmio()`, `handle_io()`, `handle_cpuid()`), and encrypted-memory hooks (`tdx_enc_status_change_prepare/finish()`, `tdx_kexec_begin()/finish()`).

Dependencies: TDX module ABI from `asm/tdx.h`, x86 platform/paravirt hooks, page-table helpers, and generic encrypted-memory APIs.

Integration role: TDX counterpart to SEV core. It wires TDX into x86 platform ops, handles virtualization exceptions, and coordinates guest/shared memory semantics with the VMM and TDX module.

Risks: page-state mismatch comments are explicit: private mapping to shared page can cause unrecoverable shutdown. `handle_mmio()` only supports kernel MMIO and rejects split-page accesses. `tdx_map_gpa()` trusts VMM retry GPA only after sanity checks and caps no-progress retries.

Study notes: read `tdx_early_init()` first for high-level architecture, then `virt_exception_kernel()` for runtime exception behavior, then the enc-status hooks for memory-conversion semantics.

## `sources/bpf-next/arch/x86/crypto/Kconfig`
Purpose: Kconfig menu declaring x86-accelerated crypto algorithm options and their feature/dependency graph.

Important symbols/configuration: options for AES-NI, Blowfish, Camellia, CAST5/6, Serpent, SM4, Twofish, ARIA, and AEGIS-128 backends, with `depends on`, `select`, and `imply` relationships. Notable here are `CRYPTO_AES_NI_INTEL` and `CRYPTO_AEGIS128_AESNI_SSE2`, which map to the assembly/glue files shown later.

Dependencies: Kconfig selects core crypto framework pieces (`CRYPTO_AEAD`, `CRYPTO_SKCIPHER`, `CRYPTO_LIB_AES`, etc.) and architecture constraints like `64BIT`.

Integration role: build-time feature gate for x86 crypto backends; controls whether the Makefile emits the corresponding objects.

Risks: `select`/`imply` combinations influence transitive build inclusion and can surprise when reasoning about minimal configs. Help text documents ISA prerequisites but enforcement is still partly in runtime CPU checks in module init code.

Study notes: use this with `arch/x86/crypto/Makefile` to map config symbol -> built object set.

## `sources/bpf-next/arch/x86/crypto/Makefile`
Purpose: Kbuild mapping from x86 crypto config symbols to object archives and object member lists.

Important symbols/configuration: per-algorithm `obj-$(CONFIG_...)` rules and composite object member lists such as `aesni-intel-y := aesni-intel_asm.o aesni-intel_glue.o`, with 64-bit extras including `aes-ctr-avx-x86_64.o` and `aes-gcm-aesni-x86_64.o`.

Dependencies: Kconfig symbols from the adjacent `Kconfig`.

Integration role: ties configuration to concrete implementation units, especially mixed C/assembly backends.

Risks: none in runtime logic; build linkage is the main concern. Composite object composition is ABI-relevant for symbol provenance and init/exit registration.

Study notes: use this file to locate which assembly files augment which top-level crypto module.

## `sources/bpf-next/arch/x86/crypto/aegis128-aesni-asm.S`
Purpose: hand-written AES-NI/SSE4.1 implementation of the AEGIS-128 AEAD core.

Important symbols/configuration: exported entry points `aegis128_aesni_init`, `_ad`, `_enc`, `_dec`, `_enc_tail`, `_dec_tail`, and `_final`; macroized state update `aegis128_update`; partial block load/store helpers for tails; constants `.Laegis128_const_{0,1}` and `.Lzeropad_mask`.

Dependencies: AESENC instruction set, Linux linkage macros, and the state/key layout expected by the glue C file.

Integration role: performance-critical primitive implementation used by `aegis128-aesni-glue.c` inside kernel FPU sections.

Risks: tail handling depends on careful overlapping scalar loads/stores and zero-padding. State rotation is manually encoded in multiple fast paths, so any layout mismatch with the C structs would corrupt authentication.

Study notes: the functions operate on five 128-bit state blocks. `*_tail` paths are especially worth studying because they combine partial block I/O with state update and masking.

## `sources/bpf-next/arch/x86/crypto/aegis128-aesni-glue.c`
Purpose: Linux crypto API AEAD glue for the AEGIS-128 AES-NI/SSE4.1 assembly core.

Important symbols/configuration: local state/context structs (`aegis_block`, `aegis_state`, `aegis_ctx`), assembly prototypes, AAD processing (`crypto_aegis128_aesni_process_ad()`), encrypt/decrypt walker (`crypto_aegis128_aesni_process_crypt()`), key/authsize setters, request path `crypto_aegis128_aesni_crypt()`, and registered algorithm descriptor `crypto_aegis128_aesni_alg`.

Dependencies: crypto AEAD/skcipher/scatterwalk internals, kernel FPU API, x86 CPU feature checks, and the assembly symbols above.

Integration role: exposes the low-level AEGIS implementation as kernel AEAD algorithm names `aegis128` / `aegis128-aesni`.

Risks: FPU begin/end must bracket all SIMD usage correctly across walker steps. Decryption verifies authenticity by XOR-accumulating the computed tag into the received tag buffer and comparing against zero; correctness depends on the assembly finalizer’s contract.

Study notes: the C side is thin; most interesting logic is scatterlist handling and the split between associated-data absorption, payload transform, and final tag generation.

## `sources/bpf-next/arch/x86/crypto/aes-ctr-avx-x86_64.S`
Purpose: vectorized x86_64 AES-CTR and AES-XCTR implementations for three ISA tiers: AES-NI+AVX, VAES+AVX2, and VAES+AVX512BW/VL+BMI2.

Important symbols/configuration: macro-generated functions `aes_ctr64_crypt_aesni_avx`, `aes_xctr_crypt_aesni_avx`, `aes_ctr64_crypt_vaes_avx2`, `aes_xctr_crypt_vaes_avx2`, `aes_ctr64_crypt_vaes_avx512`, and `aes_xctr_crypt_vaes_avx512`; vector-length parameterization via `VL`; partial tail helpers; counter-preparation macros; and AES round loops.

Dependencies: AES/VAES ISA, AVX/AVX2/AVX512 register semantics, the `crypto_aes_ctx` round-key layout, and Linux linkage/CFI macros.

Integration role: optimized leaf implementation likely called from the AES-NI glue/backend for CTR/XCTR modes when CPU features permit.

Risks: the code intentionally leaves some counter management to callers for regular CTR, including carry handling across the low 64 bits. ABI assumptions about key layout and “final call may be partial” semantics are central.

Study notes: the comments are unusually strong and define both algorithmic contract and caller obligations. Focus on `_aes_ctr_crypt` and how it specializes across vector widths.

## `sources/bpf-next/arch/x86/crypto/aes-gcm-aesni-x86_64.S`
Purpose: AES-GCM implementation for x86_64 targeting AES-NI/PCLMULQDQ, with both SSE-style and AVX-encoded variants generated from the same macros.

Important symbols/configuration: precompute/update/final symbol families for both suffixes (`*_aesni`, `*_aesni_avx`), offsets into `struct aes_gcm_key_aesni`, GHASH multiplication/reduction macros (`_ghash_mul*`, `_ghash_reduce`), 8-block interleaved AES+GHASH update loops, and final constant-time tag verification path for decryption.

Dependencies: AES-NI, PCLMULQDQ, SSE4.1 or AVX, Linux linkage, and the key-struct layout defined elsewhere in the AES-GCM glue/backend.

Integration role: performance-critical authenticated-encryption backend used by the x86 AES-NI crypto module for GCM mode.

Risks: correctness depends on exact struct offsets, byte-reflection conventions for GHASH, and careful handling of partial final blocks. The decryption finalizer masks comparison to `taglen` bytes and must remain constant-time.

Study notes: this file is heavily commented and explains design tradeoffs well. Read `aes_gcm_precompute_*` for key-setup format, then `aes_gcm_{enc,dec}_update_*` for the main pipeline, then `aes_gcm_*_final_*` for tag handling.
