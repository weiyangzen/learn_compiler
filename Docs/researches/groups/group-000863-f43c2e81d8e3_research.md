## `sources/bpf-next/arch/s390/boot/ipl_report.c`
- Purpose: parses the s390 IPL report early in boot, extracts secure-IPL certificate/component report blocks, and preserves/copies them into bootdata so later kernel code can access them after decompressor memory is freed.
- Important symbols: preserved bootdata `ipl_secure_flag`, `ipl_cert_list_addr/size`, transient `early_ipl_comp_list_addr/size`, globals `certs`, `comps`, `ipl_report_needs_saving`; `for_each_rb_entry()` bounds iteration by `rb->len`; `read_ipl_report()` locates `IPL_RBT_CERTIFICATES` and `IPL_RBT_COMPONENTS`; `save_ipl_cert_comp_list()` allocates `RR_CERT_COMP_LIST`, copies entries, then frees `RR_IPLREPORT`.
- Dependencies/integration: relies on lowcore IPL parmblock pointer, `ipl_block_valid`/`ipl_block.hdr.flags`, `physmem_reserve/alloc/free`, and `intersects()` for reservation conflict checks via `physmem_info.c`.
- Risks/study notes: entry walking trusts on-boot structure lengths and only does coarse bounds checks; certificate payloads are copied from physical addresses recorded in report entries, so correctness depends on reserving report memory until `save_ipl_cert_comp_list()` runs.

## `sources/bpf-next/arch/s390/boot/ipl_vmparm.c`
- Purpose: boot-side wrapper that directly reuses `../kernel/ipl_vmparm.c`.
- Important symbols/configuration: no local logic; behavior is entirely inherited from the included kernel implementation.
- Dependencies/integration: keeps one code path for boot and kernel IPL VM parameter handling, reducing divergence.
- Risks/study notes: any boot-specific constraints must already be satisfied by the included file; review the included source for real semantics.

## `sources/bpf-next/arch/s390/boot/kaslr.c`
- Purpose: provides early randomness and random placement selection for s390 boot-time KASLR.
- Important symbols: `check_prng()` probes CPACF PRNG capabilities and selects `PRNG_MODE_TRNG`, `SHA512`, or `TDES`; `get_random(limit, &value)` seeds/generates one `unsigned long`; `randomize_within_range()` enumerates valid aligned holes below `physmem_alloc_pos`; `iterate_valid_positions()` counts or resolves candidate slots while excluding reserved ranges.
- Dependencies/integration: depends on CPACF (`cpacf_query_func`, `cpacf_trng`, `cpacf_prno`, `cpacf_kmc`), TOD clock, `physmem_info.reserved[]`, and `for_each_physmem_usable_range`; used by `startup.c` to choose randomized physical and virtual placements.
- Risks/study notes: `get_random()` returns modulo `limit`, so placement selection is slightly biased unless `limit` divides RNG range; TDES fallback is entropy-light compared with TRNG/PRNO and is primarily a compatibility path.

## `sources/bpf-next/arch/s390/boot/kmsan.c`
- Purpose: stub implementation satisfying KMSAN boot linkage.
- Important symbols: `kmsan_unpoison_memory()` is intentionally empty.
- Dependencies/integration: avoids bringing full KMSAN runtime into decompressor/early boot.
- Risks/study notes: early boot does not actually track/unpoison shadow state here; memory-sanitizer expectations are deferred until later initialization.

## `sources/bpf-next/arch/s390/boot/machine_kexec_reloc.c`
- Purpose: boot-side wrapper for shared machine kexec relocation logic.
- Important symbols/configuration: just `#include "../kernel/machine_kexec_reloc.c"`.
- Dependencies/integration: shares relocation code with non-boot kernel path.
- Risks/study notes: real behavior is outside this file; inspect included source for ABI-sensitive relocation semantics.

## `sources/bpf-next/arch/s390/boot/mem.S`
- Purpose: boot-side reuse of common s390 memory assembly helpers.
- Important symbols/configuration: includes `../lib/mem.S`.
- Dependencies/integration: keeps low-level memcpy/memset style routines identical across boot and regular arch code.
- Risks/study notes: assembly ABI and register conventions are inherited from the included file.

## `sources/bpf-next/arch/s390/boot/pgm_check.c`
- Purpose: early program-check handler that either applies exception-table fixups or emits a crash dump and halts in disabled-wait.
- Important symbols: `print_stacktrace()` walks `struct stack_frame` on boot stack; `ex_handler()` scans `__start___ex_table..__stop___ex_table` and only handles `EX_TYPE_FIXUP`; `do_pgm_check()` prints version, command line, fault code, KASLR offsets, PSW, GPRs, last break address, then converts current PSW to disabled wait.
- Dependencies/integration: uses boot console helpers from `printk.c`, lowcore/PSW accessors, symbol formatting `%pS`, KASLR globals, and exception table metadata emitted by linker/build.
- Risks/study notes: exception-table scan is linear; stacktrace assumes valid aligned backchain progression; after dumping, handler does not recover except via explicit extable fixup.

## `sources/bpf-next/arch/s390/boot/physmem_info.c`
- Purpose: central early physical-memory discovery, reservation, and allocation manager for the decompressor.
- Important symbols: global bootdata `physmem_info`, `physmem_alloc_pos`, `physmem_alloc_ranges`; detection paths `diag500_storage_limit()`, `sclp_early_get_memsize()`, fallback `search_mem_end()`, online-range discovery via `sclp_early_read_storage_info()` / `diag260()`; allocators `physmem_reserve/free`, `physmem_alloc_range`, top-down `physmem_alloc`, and fatal `die_oom()`.
- Dependencies/integration: feeds all later boot code (`startup.c`, `kaslr.c`, `vmem.c`, IPL report save path); intersects reservations with IPL certificates via `ipl_report_certs_intersects()`; depends on SCLP, DIAG instructions, `for_each_physmem_*` macros, boot logging, and sparsemem layout constants.
- Risks/study notes: allocator model mixes single-slot reserved types and chained top-down ranges; correctness depends on reserved-range bookkeeping staying coherent. `__physmem_alloc_range()` searches backward through usable ranges and can fail if alignment/range fragmentation is underestimated.

## `sources/bpf-next/arch/s390/boot/printk.c`
- Purpose: minimal early printk implementation with ring buffer, loglevel filtering, optional timestamps, and decompressor-symbol resolution for `%pS`.
- Important symbols: bootdata `boot_rb`, `boot_rb_off`, `boot_earlyprintk`, `bootdebug_filter`, `bootdebug`; formatter helpers `as_hex`, `as_dec`, `strpad`, `findsym`, `strsym`; `boot_printk()` supports `%s`, `%pS`, `%d/%i/%u/%x`, width and limited length modifiers; `boot_rb_dump()` replays buffered messages.
- Dependencies/integration: emits through `sclp_early_printk`, uses linker-provided `_decompressor_syms_start/end`, and stores messages for post-mortem boot diagnostics.
- Risks/study notes: formatting support is intentionally narrow; unsupported specifiers bail out early. Ring buffer is overwrite-on-wrap and stores NUL-separated entries, so message boundaries matter.

## `sources/bpf-next/arch/s390/boot/sclp_early_core.c`
- Purpose: adapts the generic early SCLP implementation for decompressor needs by supplying a page-aligned, <2GB SCCB buffer.
- Important symbols: includes shared `drivers/s390/char/sclp_early_core.c`; local static buffer `__sclp_early_sccb[EXT_SCCB_READ_SCP]`; `sclp_early_setup_buffer()` calls `sclp_early_set_buffer()`.
- Dependencies/integration: required before early SCLP info reads/console output in `startup.c`.
- Risks/study notes: buffer placement constraint is explicit because SCLP firmware interface has addressing/alignment requirements.

## `sources/bpf-next/arch/s390/boot/stackprotector.c`
- Purpose: boot wrapper for shared stack protector setup with boot-specific log prefix.
- Important symbols/configuration: `boot_fmt("stackprot: ...")`, includes `../kernel/stackprotector.c`.
- Dependencies/integration: invoked from `startup.c` via `stack_protector_apply_early(text_lma)`.
- Risks/study notes: all substantive canary setup logic lives in included kernel file.

## `sources/bpf-next/arch/s390/boot/startup.c`
- Purpose: main s390 decompressor/boot orchestration: parses environment, detects platform features, computes memory layout, relocates/deploys kernel, builds page tables, applies relocations/alternatives, and jumps into decompressed kernel.
- Important symbols: preserved bootdata for VM layout, vmalloc/modules/vmemmap ranges, NX masks, TOD state, `oldmem_data`; detection helpers `detect_machine_type()`, `detect_diag288()`, `detect_diag9c()`, `detect_facilities()`, `cmma_init()`; layout helpers `setup_ident_map_size()`, `setup_kernel_memory_layout()`, `setup_vmalloc_size()`; relocation helpers `kaslr_adjust_relocs()`, `kaslr_adjust_got()`, `kaslr_adjust_vmlinux_info()`.
- Dependencies/integration: coordinates nearly every boot module: IPL report, SCLP, UV, physmem, KASLR RNG, `setup_vmem()`, alternatives, stack protector, lowcore handoff. The linker-provided `vmlinux_info` ABI is critical for offsets/sizes.
- Risks/study notes: ordering is deliberate and documented, especially around clearing `.bss`, reloc fixups, page-table setup, and bootdata copy. Several paths disable KASLR automatically for crash dump or stand-alone dump. Physical and virtual KASLR offsets are coupled so large-page mappings stay valid.

## `sources/bpf-next/arch/s390/boot/string.c`
- Purpose: boot-safe string/memory helpers, partly by including generic `lib/string.c` with sanitizers disabled and partly by providing small local implementations.
- Important symbols: local `strncmp`, `sized_strscpy`, `memset64`, `skip_spaces`, `strim`, `simple_strtoull`, `simple_strtol`, `kstrtobool`; base autodetection in `simple_guess_base()`.
- Dependencies/integration: used throughout early boot where full kernel runtime/config instrumentation is unavailable.
- Risks/study notes: parser helpers are intentionally limited; e.g. `simple_strtoull()` only handles digit/letter forms and simple `0x`/octal conventions.

## `sources/bpf-next/arch/s390/boot/trampoline.S`
- Purpose: tiny assembly jump trampoline to load the final kernel PSW.
- Important symbols: `jump_to_kernel` executes `lpswe 0(%r2)`.
- Dependencies/integration: called at end of `startup_kernel()` with prepared PSW; intentionally separate from `__load_psw()` so GDB lx-symbol tooling can breakpoint it distinctly.
- Risks/study notes: ABI is minimal and architecture-specific: `%r2` must point to a valid PSW image.

## `sources/bpf-next/arch/s390/boot/uv.c`
- Purpose: early Ultravisor/protected-virtualization discovery and sanitization.
- Important symbols: preserved bootdata `prot_virt_guest`, `prot_virt_host`, `uv_info`; `uv_query_info()` issues `UVC_CMD_QUI`, copies capability fields into `uv_info`, and marks guest mode if shared-access calls exist; `adjust_to_uv_max()` caps address limits by `uv_info.max_sec_stor_addr`; `sanitize_prot_virt_host()` disables host mode unless all prerequisites hold.
- Dependencies/integration: used by `startup.c` when choosing address-space limits and feature policy; relies on facility 158, `uv_call()`, `oldmem_data`, IPL dump state, and KVM config.
- Risks/study notes: query accepts `UVC_RC_MORE_DATA` and ignores unknown extra payload, so consumers only see the subset copied here.

## `sources/bpf-next/arch/s390/boot/uv.h`
- Purpose: local header exposing the small UV boot API.
- Important symbols: `adjust_to_uv_max()`, `sanitize_prot_virt_host()`, `uv_query_info()`.
- Dependencies/integration: included by `startup.c`; keeps boot module coupling explicit.
- Risks/study notes: no data declarations here; preserved globals live in `uv.c`.

## `sources/bpf-next/arch/s390/boot/version.c`
- Purpose: builds human-readable kernel version string for early diagnostics.
- Important symbols: `const char kernel_version[] = UTS_RELEASE " (...)" UTS_VERSION`.
- Dependencies/integration: consumed by panic/program-check/OOM reporting.
- Risks/study notes: entirely generated-build metadata driven.

## `sources/bpf-next/arch/s390/boot/vmem.c`
- Purpose: constructs early kernel page tables and address-space control structures, including identity map, kernel map, lowcore mappings, and optional KASAN shadow population.
- Important symbols: preserved `s390_invalid_asce`, optional `direct_pages_count`; `enum populate_mode` drives physical-address resolution and mapping style; allocators `boot_crst_alloc()`/`boot_pte_alloc()` source from `RR_VMEM`; large-page opportunism via `try_get_large_pud_pa()` / `try_get_large_pmd_pa()`; `setup_vmem()` builds CRST hierarchy, maps lowcore first, then identity/kernal/amode31/abs-lowcore, loads ASCEs into control registers.
- Dependencies/integration: uses layout decisions from `startup.c`, physical allocations from `physmem_info.c`, s390 MMU helpers/macros, KASAN boot metadata embedded in `vmlinux_info`, and machine lowcore state.
- Risks/study notes: mapping order matters to avoid accidentally covering lowcore with a large identity page. `init_mm.pgd` is temporarily rewritten from virtual to physical address before DAT is on. KASAN zero-shadow shortcuts install shared shadow tables for large aligned spans.

## `sources/bpf-next/arch/s390/boot/vmlinux.lds.S`
- Purpose: linker script for the s390 decompressor image, defining boot sections, embedded vmlinux metadata, relocation tables, compressed payload placement, secure-boot trailer, and strict zero-size assertions for forbidden dynamic-link sections.
- Important symbols/configuration: `ENTRY(startup)`, `BOOT_DATA`, `BOOT_DATA_PRESERVED`, decompressor stacks in `.bss`, `_vmlinux_info`, `_decompressor_syms_start/end`, `__vmlinux_relocs_64_start/end`, `_compressed_start/end`, `.sb.trailer`; asserts `.got.plt` is empty or reserved-only and `.plt`/`.rela.dyn` are empty.
- Dependencies/integration: drives many hard-coded symbols consumed by `startup.c`, `printk.c`, `pgm_check.c`, and boot assembly. ABI between linker output and C code is tight.
- Risks/study notes: comments document special cases such as `.bss` belonging to the decompressor, not decompressed kernel. Secure-boot trailer placement is alignment-sensitive.

## `sources/bpf-next/arch/s390/crypto/Kconfig`
- Purpose: Kconfig menu for s390 accelerated crypto algorithms.
- Important symbols/configuration: `CRYPTO_AES_S390` and `CRYPTO_HMAC_S390` tristates; `CRYPTO_AES_S390` selects `CRYPTO_SKCIPHER`, `CRYPTO_HMAC_S390` selects `CRYPTO_HASH`.
- Dependencies/integration: gates module/object inclusion in `arch/s390/crypto/Makefile`; help text documents hardware generation support levels for AES modes.
- Risks/study notes: this subset omits configs for `PAES`, `PHMAC`, and `S390_PRNG`, implying those symbols are declared elsewhere.

## `sources/bpf-next/arch/s390/crypto/Makefile`
- Purpose: object build map for s390 crypto components.
- Important symbols/configuration: conditional objects `aes_s390.o`, `paes_s390.o`, `prng.o`, `hmac_s390.o`, `phmac_s390.o`; unconditional `arch_random.o`.
- Dependencies/integration: mirrors Kconfig and other arch config symbols into build artifacts.
- Risks/study notes: compile-time feature selection is fragmented across multiple config symbols, not all visible in this subset.

## `sources/bpf-next/arch/s390/crypto/aes_s390.c`
- Purpose: hardware-accelerated AES implementation for s390, registering `ecb(aes)`, `cbc(aes)`, `ctr(aes)`, `xts(aes)` and `gcm(aes)` using CPACF with software fallbacks where needed.
- Important symbols: context types `s390_aes_ctx`, `s390_xts_ctx`; per-mode `*_set_key` choose CPACF function codes and store raw keys; fallback plumbing allocates same-name software skciphers; CTR uses shared page `ctrblk` under `ctrblk_lock`; GCM implements its own scatterlist walkers (`gcm_sg_walk`) around `cpacf_kma()`.
- Dependencies/integration: relies on Linux crypto API registration, CPACF function probing/query masks, skcipher walk helpers, scatterwalk, and module CPU feature matching on `S390_CPU_FEATURE_MSA`.
- Risks/study notes: mode availability is runtime-probed per function code, so some algorithms may register while others do not. GCM code is intricate because it streams AAD/plaintext across potentially fragmented SGs; correctness depends on walk buffering and tag handling.

## `sources/bpf-next/arch/s390/crypto/arch_random.c`
- Purpose: exposes arch-random availability state and a usage counter.
- Important symbols: `DEFINE_STATIC_KEY_FALSE(s390_arch_random_available)`, exported `atomic64_t s390_arch_random_counter`.
- Dependencies/integration: consumed by higher-level arch random infrastructure elsewhere.
- Risks/study notes: this file only defines state; no generation path is present here.

## `sources/bpf-next/arch/s390/crypto/hmac_s390.c`
- Purpose: synchronous HMAC-SHA224/256/384/512 implementation using s390 KMAC/KIMD/KLMD instructions.
- Important symbols: `s390_hmac_ctx` holds key block; `s390_kmac_sha2_ctx` tracks parameter block, GR0 control bits, and processed length; `s390_hmac_sha2_setkey/init/update/finup/digest/export/import` implement shash API; macro `S390_HMAC_SHA2_ALG` instantiates four algorithms.
- Dependencies/integration: depends on CPACF SHA/KMAC availability, Linux shash API, SHA2 constants, and export/import state formats sized to standard SHA state structures.
- Risks/study notes: update only processes whole blocks and returns remainder length to the generic shash buffering model. Export/import state layout is custom and derived from blocksize/digestsize, so compatibility matters if touched.

## `sources/bpf-next/arch/s390/crypto/paes_s390.c`
- Purpose: protected-key AES driver for ECB/CBC/CTR/XTS, using the pkey subsystem to derive CPACF-digestible protected keys and a crypto engine to serialize retries when keys expire.
- Important symbols: context types `s390_paes_ctx`, `s390_pxts_ctx` with `pk_state`, `pk_lock`, `via_engine_ctr`, raw key blobs and converted `paes_protkey`; `convert_key()`, `paes_convert_key()`, `pxts_convert_key()` manage protected-key lifecycle; per-mode `*_do_crypt()` retry on CPACF returning short progress and can fall back to async engine rescheduling via `-ENOSPC`.
- Dependencies/integration: depends on CPACF protected-key function codes, `asm/pkey.h`, crypto engine framework, misc device backing for engine creation, and optional clear-key token wrapping controlled by module param `clrkey`.
- Risks/study notes: concurrency model intentionally tolerates races in key re-conversion because expired keys are detected by hardware and retried. Request-order preservation is handled by forcing subsequent requests through the engine once a tfm has queued work.

## `sources/bpf-next/arch/s390/crypto/phmac_s390.c`
- Purpose: protected-key asynchronous HMAC-SHA224/256/384/512 using CPACF PHMAC and pkey-derived protected HMAC keys.
- Important symbols: `phmac_tfm_ctx` mirrors PAES protected-key state; `kmac_sha2_ctx` stores parameter block, GR0 state, buffer, and lengths; `hash_walk_helper` wraps `crypto_hash_walk`; `phmac_kmac_update/final` handle synchronous or engine-driven retries; `phmac_setkey()` embeds raw selftest keys into pkey clear-key token format when `!tested`; macro `S390_ASYNC_PHMAC_ALG` defines four ahash engine algs.
- Dependencies/integration: uses crypto engine, CPACF KMAC/PHMAC/KLMD, pkey conversion, misc device-backed engine, and ahash state import/export.
- Risks/study notes: request context is stateful across async retries; `async_op` determines whether queued work resumes update, final, or finup. Like PAES, protected-key expiry is surfaced as `-EKEYEXPIRED` and converted into engine rescheduling.

## `sources/bpf-next/arch/s390/crypto/prng.c`
- Purpose: exposes `/dev/prandom` backed by s390 hardware PRNG facilities, with selectable TDES or SHA-512 DRBG modes, optional TRNG-assisted seeding, sysfs controls, and FIPS self-tests.
- Important symbols: module params `mode`, `chunksize`, `reseed_limit`; workspace unions `prng_ws_s` and `prno_ws_s`; `generate_entropy()` mixes TOD-clock samples and `get_random_bytes()` then hashes via SHA-512; TDES path uses `cpacf_kmc(CPACF_KMC_PRNG)`; SHA-512 path selftests against fixed vectors, seeds with TRNG or synthesized entropy, and performs conditional continuous test in FIPS mode.
- Dependencies/integration: misc device registration, sysfs attributes, CPACF KMC/PRNO/TRNG, `get_random_bytes`, scheduler/signal handling, and FIPS state.
- Risks/study notes: SHA-512 mode is preferred when PRNO is available; TDES mode is compatibility. Error paths set `prng_errorflag`, causing later reads to fail with `-EPIPE`. Entropy-generation assumptions are explicitly heuristic, not formal entropy estimation.

## `sources/bpf-next/arch/s390/hypfs/Makefile`
- Purpose: build map for s390 hypervisor filesystem support and optional filesystem frontends.
- Important symbols/configuration: `CONFIG_S390_HYPFS` builds debugfs/diag/vm/sprp pieces; `CONFIG_S390_HYPFS_FS` adds diag/vm filesystem population and inode support.
- Dependencies/integration: separates debugfs collection from hypfs filesystem exposure.
- Risks/study notes: init sequencing across these objects matters; most runtime glue is in `hypfs_dbfs.c`.

## `sources/bpf-next/arch/s390/hypfs/hypfs.h`
- Purpose: shared declarations for hypfs debugfs/filesystem backends and hypervisor-specific providers.
- Important symbols: file mode macros, create helpers `hypfs_mkdir/create_u64/create_str`, init/exit hooks for LPAR/zVM/diag0c/sprp, `hypfs_fs_init()` wrapper, and debugfs abstraction types `hypfs_dbfs_file` / `hypfs_dbfs_data`.
- Dependencies/integration: central interface tying together debugfs data producers and filesystem creators.
- Risks/study notes: `hypfs_dbfs_file` expects provider-supplied `data_create` and `data_free`; lifetime/locking discipline is delegated to callers.

## `sources/bpf-next/arch/s390/hypfs/hypfs_dbfs.c`
- Purpose: generic debugfs front-end for hypfs data producers.
- Important symbols: per-read allocation `hypfs_dbfs_data_alloc/free`, `dbfs_read()` creates a fresh snapshot buffer on each read, optional `dbfs_ioctl()` path guarded by lockdown state, `hypfs_dbfs_create_file()` selects fops depending on ioctl availability.
- Dependencies/integration: initializes debugfs root `s390_hypfs`, then chains `hypfs_diag_init()`, `hypfs_vm_init()`, `hypfs_sprp_init()`, `hypfs_diag0c_init()`, and optional filesystem init.
- Risks/study notes: read path serializes producer callbacks with `df->lock` only during buffer creation, not user copyout. Init failure unwinds subsystems manually; no module-exit companion is shown here because this is `device_initcall` setup.

## `sources/bpf-next/arch/s390/hypfs/hypfs_diag.c`
- Purpose: probes and captures LPAR hypervisor accounting via DIAG 204, and exports raw extended data to debugfs plus structured hypfs content through fs helpers.
- Important symbols: persistent probe results `diag204_store_sc`, `diag204_info_type`, cached `diag204_buf`; `diag204_get_buffer()` allocates either one-page simple or multi-page extended buffer; `diag204_probe()` tries STIB7, then STIB6, then STIB4; `diag204_store()` retries on `-EBUSY`; debugfs payload wraps raw data with `dbfs_d204_hdr`.
- Dependencies/integration: uses `diag204()` and `diag204_has_bif()`, creates debugfs file only for extended format, and delegates tree-building to `hypfs_diag_fs_init()`.
- Risks/study notes: extended buffer size can be large and is probed from firmware. Simple vs extended format bifurcation is foundational for consumers, which is why `hypfs_diag_fs.c` uses accessor wrappers instead of direct struct access.

## `sources/bpf-next/arch/s390/hypfs/hypfs_diag.h`
- Purpose: DIAG 204 interface header shared between raw/debugfs and filesystem-populating code.
- Important symbols: accessors `diag204_get_info_type()`, `diag204_get_buffer()`, `diag204_store()`, and optional fs init/exit wrappers.
- Dependencies/integration: hides whether filesystem support is compiled in behind inline `IS_ENABLED(CONFIG_S390_HYPFS_FS)` checks.
- Risks/study notes: real DIAG format structs live in `<asm/diag.h>`; this header only exposes control-plane helpers.

## `sources/bpf-next/arch/s390/hypfs/hypfs_diag0c.c`
- Purpose: debugfs exporter for per-CPU DIAG 0C data on z/VM.
- Important symbols: `diag0c_fn()` collects CPU-local data into per-CPU slots; `diag0c_store()` allocates a real-storage `hypfs_diag0c_data` array in `GFP_DMA`, builds CPU vector indexed by logical CPU id, and invokes `on_each_cpu`; debugfs producer `dbfs_diag0c_create()` adds TOD/header metadata.
- Dependencies/integration: active only when `machine_is_vm()`, published via `hypfs_dbfs_create_file(&dbfs_file_0c)`.
- Risks/study notes: needs 8-byte aligned real storage for the firmware call. CPU hotplug is stabilized with `cpus_read_lock()` around snapshot creation.

## `sources/bpf-next/arch/s390/hypfs/hypfs_diag_fs.c`
- Purpose: converts DIAG 204/224 raw LPAR data into structured hypfs directories/files.
- Important symbols: a large set of `*_size`/`*_field` accessor helpers abstracts simple vs extended DIAG 204 layouts; `hypfs_create_lpar_files()` and `hypfs_create_phys_files()` build `systems/*/cpus/*` and physical `cpus/*`; `diag224_get_name_table()` fetches CPU type-name table below 2GB; `hypfs_diag_create_files()` populates `systems`, optional physical CPU view, and `hyp/type`.
- Dependencies/integration: consumes `diag204_get_buffer/store` and `diag224()`; only initializes DIAG 224 name table on LPAR machines.
- Risks/study notes: structure walking is pointer-arithmetic heavy and assumes probed DIAG format consistency. CPU type-name table is EBCDIC-decoded in-place and referenced by index values found in DIAG 204 records.

## `sources/bpf-next/arch/s390/hypfs/hypfs_sprp.c`
- Purpose: debugfs/ioctl interface for DIAG 304 Set Partition-Resource Parameter operations.
- Important symbols: `hypfs_sprp_diag304()` wraps the diagnose and updates diag stats; `hypfs_sprp_create()` snapshots one-page PRP query data; `hypfs_sprp_ioctl()` only allows `HYPFS_DIAG304` for `CAP_SYS_ADMIN`; `__hypfs_sprp_ioctl()` copies command/data from userspace, validates command/subcode, optionally copies a page payload in/out, and returns firmware RC in `struct hypfs_diag304`.
- Dependencies/integration: gated by `sclp.has_sprp`, exposed as debugfs file `diag_304`, depends on physical-addressable page buffer.
- Risks/study notes: ioctl ABI is page-sized and user-pointer based; validation is minimal beyond command range and upper bits in `args[0]`, so exact struct layout from `<asm/hypfs.h>` matters.

## `sources/bpf-next/arch/s390/hypfs/hypfs_vm.c`
- Purpose: z/VM debugfs backend using DIAG 2FC to snapshot guest accounting records.
- Important symbols: query selectors `local_guest`, `all_guests`, `diag2fc_guest_query`; `diag2fc()` issues diagnose with EBCDIC-converted userid/group and returns negative residual; `diag2fc_store()` sizes then vmallocs/retries until capture succeeds; `dbfs_diag2fc_create()` adds TOD/count header.
- Dependencies/integration: only active on `machine_is_vm()`, chooses between all-guests or local-guest query based on what the hypervisor allows, and exports through debugfs file `diag_2fc`.
- Risks/study notes: DIAG 2FC size/read loop is optimistic and retries on buffer-too-small behavior by reallocating; residual-count API is slightly unusual and worth checking against asm diag spec.

## `sources/bpf-next/arch/s390/hypfs/hypfs_vm.h`
- Purpose: z/VM DIAG 2FC data structure and helper declarations.
- Important symbols: packed-like ABI structs `diag2fc_data` and `diag2fc_parm_list`, `DIAG2FC_NAME_LEN`, store/free helpers, and external `diag2fc_guest_query`.
- Dependencies/integration: consumed by both raw debugfs (`hypfs_vm.c`) and filesystem population (`hypfs_vm_fs.c`).
- Risks/study notes: structure layout is hypervisor ABI-sensitive; field naming suggests direct record serialization, not kernel-internal abstraction.

## `sources/bpf-next/arch/s390/hypfs/hypfs_vm_fs.c`
- Purpose: converts DIAG 2FC z/VM guest records into hypfs directory structure.
- Important symbols: `hypfs_vm_create_guest()` builds per-guest dirs with `onlinetime_us`, `cpus/*`, `mem/*`, and `samples/*`; flag decoding derives `capped` and `dedicated`; `hypfs_vm_create_files()` sets `hyp/type`, physical CPU count, and iterates all guests under `systems/`.
- Dependencies/integration: consumes `diag2fc_store()` snapshot and create helpers from `hypfs.h`.
- Risks/study notes: comment notes `weight_min` is misnamed and actually holds operating CPU count; this is a user-visible semantic wart preserved for compatibility.
