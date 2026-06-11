## `sources/bpf-next/include/linux/cper.h`
Defines the kernel-side ABI for UEFI CPER error records: record/section GUID constants, validation/flag bitfields, packed on-wire structs, and print/pack/unpack helpers for processor, memory, PCIe, ARM, and CXL error sections. Key dependencies are `guid_t`, `trace_seq`, and ACPI/CXL forward declarations; the integration role is firmware/hardware error decoding and userspace-facing error reporting, with main risks around strict byte packing, revision-specific layouts, and bitfield/length validity when parsing firmware-provided blobs.

## `sources/bpf-next/include/linux/cpu.h`
Top-level CPU device and lifecycle header: `struct cpu`, boot/init hooks, sysfs registration helpers, hotplug/device APIs, idle entry hooks, mitigation query APIs, and the `cpu_subsys` bus contract. It ties together device core, hotplug, SMT, PM-sleep, and speculation reporting; study the many `CONFIG_*` fallbacks because callers must tolerate no-op or stub behavior depending on SMP/hotplug/mitigation configuration.

## `sources/bpf-next/include/linux/cpu_cooling.h`
Thermal integration shim for CPU frequency/idle cooling devices, exposing cpufreq and cpuidle registration entry points when thermal support is enabled. Dependencies are `thermal.h`, OF, and cpufreq/cpuidle types; the main risk is inconsistent disabled-mode behavior (`ERR_PTR(-ENOSYS)` for cpufreq register vs `NULL` for OF register), so callers need to handle both patterns correctly.

## `sources/bpf-next/include/linux/cpu_pm.h`
Declares the CPU power-management notifier model for per-CPU and per-cluster low-power transitions via `enum cpu_pm_event` and enter/exit helpers. It integrates platform idle/suspend/hotplug code with context-saving drivers; the critical invariant is that notifications are issued with interrupts disabled, and `CONFIG_CPU_PM` off collapses everything to benign stubs.

## `sources/bpf-next/include/linux/cpu_rmap.h`
Provides the reverse-map abstraction from CPU to “nearest” object/IRQ affinity target via `struct cpu_rmap`, add/update APIs, and lookup helpers. It depends on cpumasks, krefs, and slab allocation; integration is mostly IRQ steering and affinity-aware resource selection, with risks around lifetime management, fixed-size object arrays, and assuming `near[cpu].index` is valid before population.

## `sources/bpf-next/include/linux/cpu_smt.h`
Small control surface for SMT state: exported control enum, thread count, enable/disable helpers, and hotplug-SMT entry points. It is consumed by hotplug/mitigation code and collapses to constants/stubs when SMP or HOTPLUG_SMT is absent; callers should not assume runtime support just because the API exists.

## `sources/bpf-next/include/linux/cpufeature.h`
Optional generic CPU-feature autoprobes for modules under `CONFIG_GENERIC_CPU_AUTOPROBE`, mainly through `module_cpu_feature_match()`. It depends on arch `asm/cpufeature.h` and module device tables; the macro both advertises modalias metadata and blocks init with `-ENODEV` when the feature is absent, so feature numbering and arch definitions are part of the ABI.

## `sources/bpf-next/include/linux/cpufreq.h`
Core cpufreq API header: `struct cpufreq_policy`, `cpufreq_driver`, governors, notifier API, frequency-table helpers, QoS constraints, fast-switch paths, sysfs attributes, and OF perf-domain helpers. It integrates scheduler, thermal, PM QoS, OPP/EM, hotplug, and sysfs; high-value study areas are the policy lock rules (`rwsem`/guards), sorted vs unsorted table search logic, fast-switch contracts, and config-driven stubs that radically change available behavior.

## `sources/bpf-next/include/linux/cpuhotplug.h`
Declares the CPU hotplug state machine, including the ordered `enum cpuhp_state` space and the setup/add/remove APIs for single- and multi-instance callbacks. It is the central integration point for per-subsystem CPU bringup/teardown ordering; main risks are ordering mistakes, calling variants that imply immediate startup/teardown side effects, and confusion between control-CPU, target-CPU, and online-thread phases.

## `sources/bpf-next/include/linux/cpuhplock.h`
Defines CPU hotplug locking and offlining control: read/write lock APIs, disable/enable helpers, removal entry points, and a scope guard for `cpus_read_lock`. It bridges callers to the global hotplug exclusion model; the key study note is that with `CONFIG_HOTPLUG_CPU=n` most operations become no-ops or permission failures, so lock semantics and hotplug safety guarantees disappear.

## `sources/bpf-next/include/linux/cpuidle.h`
Generic cpuidle framework contract: `cpuidle_state`, `cpuidle_device`, `cpuidle_driver`, governor registration, device/driver lifecycle, state usage accounting, context-tracking helpers, and CPU_PM wrapper macros for low-level idle entry. It integrates scheduler idle, timer broadcast, RCU/context tracking, suspend-to-idle, and optionally coupled-idle architectures; risks are subtle IRQ/RCU invariants in `ct_cpuidle_*`, state ordering requirements, and heavy `CONFIG_CPU_IDLE` fallback stubbing.

## `sources/bpf-next/include/linux/cpuidle_haltpoll.h`
Thin wrapper exposing arch-specific haltpoll enable/disable hooks only when `CONFIG_ARCH_CPUIDLE_HALTPOLL` is enabled. Integration is minimal and arch-driven; the main note is that generic code can call it unconditionally, but it may compile to empty stubs.

## `sources/bpf-next/include/linux/cpumask.h`
Primary CPU bitmap API: system masks (`possible/present/enabled/online/active/dying`), iteration macros, bit operations, parsing/printing helpers, allocators, and UP/SMP specializations. It underpins nearly all CPU topology and affinity code; study the distinction between `nr_cpu_ids`, `NR_CPUS`, and the “small/large/exact” mask sizes, because many helpers intentionally trade exactness for compile-time optimization and misuse can corrupt offstack masks or break hotplug assumptions.

## `sources/bpf-next/include/linux/cpumask_api.h`
Compatibility shim that simply includes `cpumask.h`. Its role is include-path stability rather than functionality; no independent logic or risks beyond keeping downstream include expectations intact.

## `sources/bpf-next/include/linux/cpumask_types.h`
Owns the `struct cpumask` storage definition, `cpumask_bits()`, and the tricky `cpumask_var_t` typedef that becomes either a pointer or a one-element array depending on `CONFIG_CPUMASK_OFFSTACK`. Integration role is low-level type/ABI support for `cpumask.h`; the main risk is copying or taking addresses naively across the two representations.

## `sources/bpf-next/include/linux/cpuset.h`
Cpuset scheduling and memory-placement interface: static-key enablement, task allowed CPU/mem queries, rebuild hooks, mems_allowed retry protocol, and many fast-path fallbacks when `CONFIG_CPUSETS=n`. It integrates scheduler domains, page allocator decisions, cgroups, and task affinity; important risks are the static-key ordering assumptions around `read_mems_allowed_begin()/retry()` and the fact that disabled builds silently degrade to topology-wide defaults.

## `sources/bpf-next/include/linux/crash_core.h`
Crash dump core/kdump header exposing crash memory range representation, crash-kexec hooks, ELF header preparation, hotplug notifications for kdump images, and optional dm-crypt key support. It integrates kexec, architecture crash handlers, and memory topology updates; callers must branch on `CONFIG_CRASH_DUMP`, and study should focus on reserved-memory protection hooks and hotplug-event semantics.

## `sources/bpf-next/include/linux/crash_dump.h`
Public vmcore/kdump access API: elfcorehdr allocation/reads, oldmem copying/remapping, vmcore usability checks, vmcore callback registration, device dump hooks, and helper range list management. It sits between architecture dump setup, `/proc/vmcore`, and drivers that manage special RAM; the risky bits are sentinel-address semantics (`ELFCORE_ADDR_MAX/ERR`), callback-based RAM filtering, and config-specific API disappearance.

## `sources/bpf-next/include/linux/crash_reserve.h`
Crashkernel reservation interface: parsed command-line outputs, crash resources, CMA handling, architecture defaults, and generic reservation entry points. It integrates early boot memory reservation with arch policy; study the `CONFIG_ARCH_HAS_GENERIC_CRASHKERNEL_RESERVATION` split and the default low-memory/alignment constants, since those define reserved-memory ABI and placement behavior.

## `sources/bpf-next/include/linux/crc-ccitt.h`
Declares the CCITT CRC16 table and update API plus a byte-at-a-time inline helper. Integration is straightforward checksum reuse; callers must seed/finalize according to their protocol because this header only defines the primitive.

## `sources/bpf-next/include/linux/crc-itu-t.h`
ITU-T V.41 CRC16 declarations with table, bulk API, and per-byte helper. It is another protocol-specific checksum primitive; the study note is that the bit ordering and polynomial differ from CCITT-style helpers even though both are 16-bit CRCs.

## `sources/bpf-next/include/linux/crc-t10dif.h`
Minimal T10 DIF CRC16 interface with incremental update and convenience wrapper. It is intended for storage integrity paths; the main risk is confusing the zero-seeded convenience helper with protocols that require nonzero seeds or postprocessing.

## `sources/bpf-next/include/linux/crc16.h`
Single declaration for a standard CRC-16 bulk routine. This is a tiny public API header with no policy; correctness depends entirely on callers knowing the polynomial/seed convention documented in comments.

## `sources/bpf-next/include/linux/crc32.h`
Main CRC32 family API: IEEE little-endian and big-endian CRC32, CRC32C, optimization capability flags, and Ethernet helper macros. It integrates generic callers with optional arch-accelerated backends; study the explicit non-inversion convention, endian/bit-order distinctions, and the optimization flags because protocol mismatches are easy and silent.

## `sources/bpf-next/include/linux/crc32c.h`
Alias header that just includes `crc32.h` for CRC32C users. Its role is API discoverability; there is no independent logic.

## `sources/bpf-next/include/linux/crc32poly.h`
Pure constant header exporting integer forms of the IEEE and Castagnoli CRC32 polynomials. It supports table generators and low-level implementations; the only real risk is mixing LE and BE polynomial constants.

## `sources/bpf-next/include/linux/crc4.h`
Declares a 4-bit CRC helper over a `uint64_t` bitstream and explicit bit length. Integration is niche/protocol-specific; callers need to supply the exact bit count because the API is not byte-oriented.

## `sources/bpf-next/include/linux/crc64.h`
Declares two 64-bit CRC variants: big-endian ECMA-182 and CRC64-NVME with built-in inversion semantics. This is used where stronger integrity checks are required; the important study note is that `crc64_nvme()` intentionally bakes in start/end inversion unlike the generic CRC32-style APIs.

## `sources/bpf-next/include/linux/crc7.h`
Tiny declaration for big-endian CRC7 computation. Likely protocol/driver support only; the main risk is assuming byte-order or seed behavior from the name instead of the implementation contract.

## `sources/bpf-next/include/linux/crc8.h`
Full CRC8 helper API: table sizing macros, table population for LSB/MSB bit orders, streaming `crc8()`, and validation conventions (`CRC8_INIT_VALUE`, `CRC8_GOOD_VALUE`). It is reusable across protocols but easy to misuse if the table polynomial/bit order does not match the wire format.

## `sources/bpf-next/include/linux/cred.h`
Core task credential model: `struct cred`, `group_info`, refcounting helpers, prepare/commit/abort APIs, override/revert helpers, and access macros for current/task creds. It integrates capabilities, user namespaces, keys, LSM, and task lifetime rules; the biggest risks are RCU/refcount correctness, immutability expectations for committed creds, and config-dependent multiuser/key/security fields.

## `sources/bpf-next/include/linux/crush/crush.h`
Defines the Ceph CRUSH data model: rule steps/masks, bucket algorithms and layouts, choose-arg overrides, map metadata, working-space structures, and destroy helpers. It is the core storage-placement ABI between map builders/decoders and the mapper; study should focus on fixed-point weights, bucket algorithm semantics, kernel vs userspace field differences, and the immutability/workspace split used by the mapping path.

## `sources/bpf-next/include/linux/crush/hash.h`
Declares CRUSH hash identifiers and 1- through 5-input hash helpers. Integration is limited to CRUSH placement logic; the main note is that hash type is pluggable by integer ID but only RJenkins1 is defined here.

## `sources/bpf-next/include/linux/crush/mapper.h`
Mapping-side CRUSH API: rule lookup, `crush_do_rule()`, workspace sizing, and workspace initialization. It consumes `crush_map` and optional choose-args to compute placement results; callers must preallocate enough scratch space using `crush_work_size()` or risk incorrect/unsafe mapping state handling.

## `sources/bpf-next/include/linux/crypto.h`
Foundational kernel crypto API header: algorithm type/flag taxonomy, `crypto_alg`, `crypto_tfm`, async request/completion model, and the single-block `cipher_alg` contract. It integrates algorithm registration, transform allocation, fallback policy, alignment semantics, and async completion; the critical study areas are flag meaning (`ASYNC`, `NEED_FALLBACK`, `ALLOCATES_MEMORY`, etc.), buffer-alignment guarantees, and request/TFM lifetime rules.

## `sources/bpf-next/include/linux/cs5535.h`
Hardware definitions for AMD CS5535/CS5536: MSRs, PIC/PM/GPIO/MFGPT register offsets, VSA2 probing, and helper prototypes for GPIO and timer control. It integrates board/SoC drivers with low-level x86/MSR and I/O-port operations; the main risks are chipset errata called out in comments, magic register values, cached VSA2 detection state, and implicit side effects of direct MSR/PIO access.

## `sources/bpf-next/include/linux/ctype.h`
Kernel-local character classification and case-conversion API backed by `_ctype[]`, plus fast helpers like `_tolower()` and `isodigit()`. It avoids libc semantics and explicitly does not handle `EOF`; users need to note the custom `isdigit()` implementation path and that macros evaluate through unsigned-char indexing.

## `sources/bpf-next/include/linux/cuda.h`
Interface to the Apple CUDA microcontroller used for ADB/power/RTC services: discovery, request submission, polling, time readout, and RTC setting. It integrates old Macintosh platform support with RTC/ADB layers; the visible risk is varargs request construction in `cuda_request()`, which makes call-site byte counts and argument ordering part of the effective ABI.
