## `sources/bpf-next/drivers/cpuidle/cpuidle-riscv-sbi.c`
- Purpose: RISC-V SBI cpuidle platform driver that builds per-CPU cpuidle drivers from DT idle-state nodes, optionally layering generic PM domains on top of CPUs when SBI OSI-style hierarchical topology is available.
- Important symbols/config: `struct sbi_cpuidle_data` stores per-CPU suspend parameters and attached PM-domain device; `struct sbi_domain_state` carries a per-CPU domain-selected suspend state; `sbi_cpuidle_use_osi` gates hierarchical topology; `sbi_cpuidle_use_cpuhp` enables CPU hotplug runtime-PM handling; `sbi_cpuidle_state_match` ties DT `"riscv,idle-state"` to `sbi_cpuidle_enter_state`.
- Dependencies: SBI HSM support (`riscv_sbi_hsm_is_supported()`, `riscv_sbi_hart_suspend()`), DT helpers (`dt_init_idle_driver()`, `of_get_cpu_state_node()`), optional genpd helpers from `dt_idle_genpd.*`, runtime PM/genpd, CPU PM wrappers, per-CPU cpuidle core registration.
- Integration role: `sbi_cpuidle_probe()` detects whether all CPU DT nodes expose `power-domains`/`power-domain-names`, builds PM domains from `/cpus/power-domains`, initializes one cpuidle driver per present CPU, and rewires the deepest state to domain-aware entry when OSI topology is active.
- Risks/study notes: deepest-state replacement assumes domain states are always deeper than CPU-local ones; failure unwinding unregisters using `while (--cpu >= 0)` after `for_each_present_cpu()`, which is slightly awkward around sparse CPU numbering; domain state is per-CPU scratch state and must be cleared on resume/hotunplug to avoid stale suspend parameters.

## `sources/bpf-next/drivers/cpuidle/cpuidle-tegra.c`
- Purpose: ARM Tegra cpuidle driver exposing C1, C7, and CC6 states, including coupled cluster power-off handling for platforms where multiple CPUs must coordinate entry.
- Important symbols/config: `enum tegra_state` defines `TEGRA_C1`, `TEGRA_C7`, `TEGRA_CC6`; `tegra_idle_barrier`/`tegra_abort_flag` coordinate coupled entry aborts; `tegra_idle_driver` declares the state table and marks CC6 with `CPUIDLE_FLAG_COUPLED`.
- Dependencies: Tegra flow controller, PMC, suspend paths, Trusted Foundations firmware hook, ARM cpuidle helpers, coupled-idle core support, `CONFIG_PM_SLEEP` for deeper states.
- Integration role: probe tailors the shared driver to chip ID and suspend-mode readiness, disabling unsupported states for Tegra20/114/124 and then registering one driver over `cpu_possible_mask`.
- Risks/study notes: CC6 entry depends on secondaries parking and GIC/cluster shutdown ordering; `tegra_cpuidle_coupled_barrier()` explicitly aborts on pending SGIs because GIC pending SGI state is not preserved; C7 selection is remapped on Tegra30 CPU0 because CPU0 power-gating semantics affect the whole cluster.

## `sources/bpf-next/drivers/cpuidle/cpuidle-ux500.c`
- Purpose: Minimal dual-state cpuidle driver for Ux500/DB8500 that upgrades from WFI to PRCMU-managed retention when all online CPUs rendezvous.
- Important symbols/config: `master` atomic counts CPUs entering idle; `master_lock` serializes “master CPU” selection; `ux500_idle_driver` exposes WFI plus `"ApIdle"` with timer-stop semantics.
- Dependencies: PRCMU APIs (`prcmu_gic_decouple()`, `prcmu_copy_gic_settings()`, `prcmu_set_power_state()`), SMP helpers, generic cpuidle registration.
- Integration role: probe only enables PRCMU wakeup sources and registers the static driver; deeper-state entry itself performs the coordination and hardware programming.
- Risks/study notes: retention entry is safe only after GIC decouple, remote CPU WFI confirmation, and no pending IRQs in GIC/PRCMU; the path relies on manual recoupling on some failures and always decrements `master`, so reasoning about lock/error paths matters.

## `sources/bpf-next/drivers/cpuidle/cpuidle-zynq.c`
- Purpose: Simple Zynq cpuidle driver offering WFI and a placeholder “RAM self refresh” state.
- Important symbols/config: `ZYNQ_MAX_STATES` is fixed at 2; `zynq_enter_idle()` currently only calls `cpu_do_idle()` with a comment for DDR self-refresh.
- Dependencies: ARM cpuidle core and platform-driver registration only.
- Integration role: probe logs startup and registers a static driver globally.
- Risks/study notes: the second state is effectively descriptive rather than fully implemented in visible code; residency/latency numbers exist, but no explicit DDR programming is shown here.

## `sources/bpf-next/drivers/cpuidle/cpuidle.c`
- Purpose: Core cpuidle runtime: state entry, deepest-state search, suspend-to-idle entry, device registration lifecycle, stats accounting, global enable/disable, and coupling to governors.
- Important symbols/config: per-CPU `cpuidle_devices`/`cpuidle_dev`; `off` and `initialized` gate availability; `find_deepest_state()` backs governor override and s2idle selection; `cpuidle_enter_state()` handles timer broadcast, MM/TLB handling, RCU-idle annotations, tracing, residency/miss counters.
- Dependencies: scheduler idle state tracking, tick/broadcast framework, tracing, PM QoS via governors, cpuidle sysfs/governor/driver helpers, optional coupled-idle support, `CONFIG_SUSPEND`.
- Integration role: this is the central glue every cpuidle driver/governor uses. `cpuidle_register()` registers a driver then per-CPU devices; `cpuidle_enter()` dispatches either normal or coupled entry; `cpuidle_install_idle_handler()` flips the global idle-loop readiness bit.
- Risks/study notes: driver `enter()` callbacks must obey IRQ/RCU contracts described in comments; broadcast fallback can demote a timer-stopping state at runtime; registration/unregistration path carefully orders sysfs, governor enable/disable, and RCU synchronization to avoid dangling state pointers.

## `sources/bpf-next/drivers/cpuidle/cpuidle.h`
- Purpose: Internal cpuidle subsystem header exposing shared globals, sysfs helpers, governor switching, idle-loop hooks, and coupled-idle abstractions.
- Important symbols/config: externs for `cpuidle_curr_governor`, `cpuidle_prev_governor`, `cpuidle_detected_devices`, `cpuidle_lock`, `cpuidle_driver_lock`; coupled-idle APIs are real only under `CONFIG_ARCH_NEEDS_CPU_IDLE_COUPLED`.
- Dependencies: used across core, driver registration, governor, and sysfs implementation files.
- Integration role: defines the internal contract between cpuidle core pieces without exposing it publicly.
- Risks/study notes: the coupled-idle stubbed helpers return safe defaults, so call sites can compile unconditionally; this file is interface-only and carries no policy.

## `sources/bpf-next/drivers/cpuidle/driver.c`
- Purpose: cpuidle driver registration layer that manages either a single global driver or per-CPU drivers, plus broadcast-timer setup and unit normalization for state metadata.
- Important symbols/config: `cpuidle_driver_lock`; `CONFIG_CPU_IDLE_MULTIPLE_DRIVERS` switches between per-CPU `cpuidle_drivers` and single `cpuidle_curr_driver`; `__cpuidle_driver_init()` populates `bctimer`, `target_residency_ns`, and `exit_latency_ns`.
- Dependencies: cpuidle core globals, governor switching, on-each-CPU broadcast timer enable/disable, CPU masks.
- Integration role: `cpuidle_register_driver()` performs validation, attaches the driver to CPUs, enables broadcast timers if required, and optionally switches to a driver-preferred governor when no explicit governor boot param was given.
- Risks/study notes: driver init warns if exit latency exceeds target residency because other code assumes the opposite; unregister restores previous governor only if the removed driver was active; multiple-driver mode rejects overlaps in CPU ownership.

## `sources/bpf-next/drivers/cpuidle/dt_idle_genpd.c`
- Purpose: Helpers for constructing CPU generic PM domains and attaching CPUs to them based on DT idle-state descriptions.
- Important symbols/config: `dt_idle_pd_alloc()` allocates a `generic_pm_domain`, parses genpd idle states, and stores driver-specific per-state `u32` data; `dt_idle_pd_init_topology()` and `dt_idle_pd_remove_topology()` build/remove parent-child domain links from DT `power-domains`.
- Dependencies: OF/genpd parsing, runtime PM, CPU device lookup, the caller-supplied `parse_state()` callback for state-specific DT decoding.
- Integration role: used by RISC-V SBI cpuidle code to model hierarchical CPU/domain idle state selection.
- Risks/study notes: each parsed state allocates a separate `u32` blob in `states[i].data`, so free paths matter; `dt_idle_attach_cpu()` marks the attached device IRQ-safe, conditionally runtime-resumes it if the CPU is online, and exposes it as a syscore device.

## `sources/bpf-next/drivers/cpuidle/dt_idle_genpd.h`
- Purpose: Public header for the DT genpd idle helpers with no-op stubs when `CONFIG_DT_IDLE_GENPD` is disabled.
- Important symbols/config: prototypes for `dt_idle_pd_alloc/free`, topology add/remove, and CPU attach/detach.
- Dependencies: consumed by cpuidle drivers that optionally integrate generic PM domains.
- Integration role: keeps call sites simple across config combinations.
- Risks/study notes: stub mode returns `NULL` or `0`, so callers must treat missing genpd support as “feature absent” rather than “hard failure”.

## `sources/bpf-next/drivers/cpuidle/dt_idle_states.c`
- Purpose: Parses DT CPU idle-state nodes into `struct cpuidle_driver` state entries.
- Important symbols/config: `init_state_node()` fills `enter`, `enter_s2idle`, residency/latency fields, flags, and names from DT; `idle_state_valid()` enforces that each idle-state phandle at a given index is identical across all CPUs in the driver mask.
- Dependencies: OF CPU/state-node helpers, `of_match_node()` against driver-supplied compatible table, cpuidle state layout.
- Integration role: common parser used by platform cpuidle drivers such as the RISC-V SBI driver to avoid repeating DT binding handling.
- Risks/study notes: missing/invalid DT properties fail state parsing; only non-coupled DT states get `enter_s2idle = enter` here; uniformity checking means heterogeneous per-CPU state lists are treated as firmware misconfiguration.

## `sources/bpf-next/drivers/cpuidle/dt_idle_states.h`
- Purpose: Thin declaration header for `dt_init_idle_driver()`.
- Important symbols/config: single prototype only.
- Dependencies: included by DT-driven cpuidle drivers.
- Integration role: separates parser implementation from consumers.
- Risks/study notes: none beyond its narrow interface role.

## `sources/bpf-next/drivers/cpuidle/governor.c`
- Purpose: cpuidle governor registry and governor switching logic.
- Important symbols/config: `param_governor` boot/module parameter storage; `cpuidle_governors` list; `cpuidle_curr_governor` and `cpuidle_prev_governor`; `cpuidle_governor_latency_req()` merges device, CPU resume-latency, and CPU wakeup-latency QoS constraints.
- Dependencies: cpuidle device list/core lock, PM QoS, CPU device lookup.
- Integration role: registering a governor can immediately switch to it based on name match or rating; switching disables devices under the old governor, swaps the governor pointer, reenables devices, then reinstalls the idle handler.
- Risks/study notes: governor switching assumes all device enable/disable hooks are safe under `cpuidle_lock`; latency requirement computation picks the minimum effective QoS ceiling by combining global and per-device constraints.

## `sources/bpf-next/drivers/cpuidle/governors/Makefile`
- Purpose: Build selection for cpuidle governor objects.
- Important symbols/config: `CONFIG_CPU_IDLE_GOV_LADDER`, `...MENU`, `...TEO`, `...HALTPOLL`.
- Dependencies: Kconfig controls which governor implementations are linked.
- Integration role: each enabled governor is compiled into the cpuidle subsystem and registers itself via initcall.
- Risks/study notes: no logic here; useful as the manifest of available governors in this subset.

## `sources/bpf-next/drivers/cpuidle/governors/gov.h`
- Purpose: Shared governor constants for timer/range heuristics.
- Important symbols/config: `RESIDENCY_THRESHOLD_NS` and `SAFE_TIMER_RANGE_NS`.
- Dependencies: used by menu and TEO governors.
- Integration role: centralizes thresholds so governor heuristics speak the same units.
- Risks/study notes: values encode policy assumptions; changing them would affect idle-state/tick-stop behavior across multiple governors.

## `sources/bpf-next/drivers/cpuidle/governors/haltpoll.c`
- Purpose: Specialized governor for virtualized environments that alternates between polling and halting, adapting per-CPU poll windows based on observed block times.
- Important symbols/config: tunables `guest_halt_poll_ns`, `guest_halt_poll_shrink`, `guest_halt_poll_grow`, `guest_halt_poll_grow_start`, `guest_halt_poll_allow_shrink`; `haltpoll_select()` chooses state 0/1 and never stops the tick.
- Dependencies: KVM paravirt detection (`kvm_para_available()`), cpuidle latency requirement, polling-state bookkeeping in `cpuidle_device`.
- Integration role: registers only when KVM paravirt is available; expects a driver where state 0 is polling and state 1 is halt-like.
- Risks/study notes: adaptation is entirely residency-driven and only updates after non-poll entries; module params directly alter governor aggressiveness.

## `sources/bpf-next/drivers/cpuidle/governors/ladder.c`
- Purpose: Classic promotion/demotion governor using recent residency history and fixed counters to climb or descend an idle-state ladder.
- Important symbols/config: per-CPU `ladder_devices`; per-state thresholds with `PROMOTION_COUNT` and `DEMOTION_COUNT`; `ladder_select_state()` uses last residency minus exit latency to decide moves.
- Dependencies: cpuidle latency QoS, state disable flags, last-state tracking.
- Integration role: simple heuristic alternative to timer-heavy governors; on init its rating is raised when `NO_HZ` is unavailable.
- Risks/study notes: promotion/demotion thresholds are static and shallowly tied to exit latencies, so it is predictable but less adaptive than menu/TEO; polling state at index 0 is specially skipped when flagged.

## `sources/bpf-next/drivers/cpuidle/governors/menu.c`
- Purpose: Timer-oriented governor that predicts idle duration using the nearest timer plus a bucketed correction factor and a repeating-interval detector.
- Important symbols/config: `struct menu_device` stores correction factors, interval history, and last timer bucket; `which_bucket()`, `get_typical_interval()`, `menu_select()`, and `menu_update()` are the core heuristics.
- Dependencies: tick/nohz APIs, `gov.h` thresholds, per-CPU governor storage, cpuidle stats such as `last_residency_ns` and polling timeout info.
- Integration role: default high-rating generic governor for many systems; it can decide both state index and whether to stop the scheduler tick.
- Risks/study notes: a lot of behavior depends on the quality of measured vs predicted idle durations and on treating early interrupts as corrections to timer optimism; `needs_update` means reflect/update are split across idle-loop iterations for low exit overhead.

## `sources/bpf-next/drivers/cpuidle/governors/teo.c`
- Purpose: Timer Events Oriented governor that models wakeup patterns with “hits” and “intercepts” per residency bin, favoring timer-driven decisions while avoiding unnecessary sleep-length lookups when shallow decisions are obvious.
- Important symbols/config: `struct teo_cpu` stores per-bin metrics plus tick-related counters; `teo_update()` decays and updates metrics after wakeup; `teo_select()` uses intercept/hit sums, latency constraints, and optional sleep-length lookup to pick a state and tick policy.
- Dependencies: tick/nohz, cpuidle QoS and stats, `gov.h` thresholds.
- Integration role: modern generic governor with rating 19, typically competing with menu.
- Risks/study notes: the logic is subtle but internally well-commented; bin boundaries are derived from driver-provided target residencies, so driver metadata quality directly affects governor behavior.

## `sources/bpf-next/drivers/cpuidle/poll_state.c`
- Purpose: Implements the generic polling idle state and a helper to install it as state 0 in a driver.
- Important symbols/config: `poll_idle()` spins with interrupts enabled until reschedule or `cpuidle_poll_time()` expires, then marks `dev->poll_time_limit`; `cpuidle_poll_state_init()` fills metadata and flags `CPUIDLE_FLAG_POLLING`.
- Dependencies: scheduler polling APIs, cpuidle core poll-time calculation, local clock.
- Integration role: provides the canonical busy-poll state that governors like haltpoll/menu/TEO reason about.
- Risks/study notes: poll limit is cached per device and reset elsewhere when state-disable sysfs changes; the loop intentionally alternates `cpu_relax()` with time checks to reduce overhead.

## `sources/bpf-next/drivers/cpuidle/sysfs.c`
- Purpose: Exposes cpuidle global, per-device, per-state, optional s2idle, and optional per-driver sysfs interfaces.
- Important symbols/config: global attrs `available_governors`, `current_driver`, `current_governor`; per-state attrs include latency, residency, usage, rejected, time, disable, above/below, default status; `store_state_disable()` toggles user disable bits under `CAP_SYS_ADMIN`.
- Dependencies: cpuidle core/device lists, kobject/sysfs infrastructure, optional `CONFIG_SUSPEND` and `CONFIG_CPU_IDLE_MULTIPLE_DRIVERS`.
- Integration role: registration paths in `cpuidle.c` call `cpuidle_add_sysfs()` and `cpuidle_add_device_sysfs()` to make cpuidle tunable and observable from userspace.
- Risks/study notes: kobject lifetime is managed via completions on release callbacks; state disable writes reset `dev->poll_limit_ns`, which affects governors relying on cached polling thresholds; `show_current_driver()` takes `cpuidle_driver_lock` then calls `cpuidle_get_driver()`, whose `get_cpu()/put_cpu()` behavior is worth checking if lock ordering is audited.

## `sources/bpf-next/drivers/crypto/Kconfig`
- Purpose: Top-level hardware crypto configuration menu, including SoC/offload drivers, helper submenus, and algorithm-selection policy.
- Important symbols/config: `menuconfig CRYPTO_HW`; extensive `config CRYPTO_DEV_*` entries with `depends on` and `select`; nested sub-sources for vendor directories like `allwinner`, `caam`, `intel`, `xilinx`.
- Dependencies: Kconfig dependency system and arch/feature symbols such as `ARCH_SUNXI`, `S390`, `PCI`, `HAS_IOMEM`, `PM`.
- Integration role: controls which hardware crypto drivers and subfeatures exist in the build, including the Allwinner drivers covered later in this manifest.
- Risks/study notes: `select` chains are significant for ABI/build behavior because they silently pull algorithm backends; some options default `y` or `m`, so platform enablement may happen automatically.

## `sources/bpf-next/drivers/crypto/Makefile`
- Purpose: Build manifest for hardware crypto drivers and subdirectories.
- Important symbols/config: `obj-$(CONFIG_CRYPTO_DEV_...)` lines map config symbols to objects or subdirs; some trees are unconditional `obj-y` (`stm32/`, `inside-secure/`, `xilinx/`, `intel/`, etc.).
- Dependencies: Kconfig symbols choose which drivers are compiled.
- Integration role: binds the `drivers/crypto` subtree into the kernel build, including `allwinner/` and individual legacy drivers.
- Risks/study notes: comments show ordering-sensitive cases, e.g. Atmel I2C before dependent modules due to `__init` ordering.

## `sources/bpf-next/drivers/crypto/allwinner/Kconfig`
- Purpose: Allwinner-specific crypto Kconfig menu for the Sun4i security system and Sun8i CE/SS engines plus optional debug/hash/PRNG/TRNG features.
- Important symbols/config: umbrella `CRYPTO_DEV_ALLWINNER`; feature flags `CRYPTO_DEV_SUN4I_SS`, `CRYPTO_DEV_SUN8I_CE`, `CRYPTO_DEV_SUN8I_SS`; optional `*_DEBUG`, `*_HASH`, `*_PRNG`, `*_TRNG`.
- Dependencies: mostly `ARCH_SUNXI`, `PM`, and the umbrella symbol; many entries `select` CryptoAPI algorithms and `CRYPTO_ENGINE`.
- Integration role: this is the entry point for enabling the Allwinner drivers compiled by the subsequent Makefiles.
- Risks/study notes: several options are boolean subfeatures of a tristate parent, so feature granularity differs between driver families; help text is the clearest source here for supported algorithms per engine generation.

## `sources/bpf-next/drivers/crypto/allwinner/Makefile`
- Purpose: Build router for Allwinner crypto subdirectories.
- Important symbols/config: `sun4i-ss/`, `sun8i-ce/`, `sun8i-ss/`.
- Dependencies: parent Allwinner Kconfig symbols.
- Integration role: isolates each hardware engine family into its own directory.
- Risks/study notes: none beyond showing that Sun4i SS and Sun8i CE are separate driver stacks.

## `sources/bpf-next/drivers/crypto/allwinner/sun4i-ss/Makefile`
- Purpose: Build recipe for the Sun4i Security System driver.
- Important symbols/config: always includes `sun4i-ss-core.o`, `...-hash.o`, `...-cipher.o`; conditionally adds `sun4i-ss-prng.o` under `CONFIG_CRYPTO_DEV_SUN4I_SS_PRNG`.
- Dependencies: tied to `CONFIG_CRYPTO_DEV_SUN4I_SS`.
- Integration role: defines the compilation unit split between registration/core, hash, cipher, and optional RNG support.
- Risks/study notes: PRNG support is optional at build time, so `sun4i_ss_ctx.seed` and RNG registration are config-guarded elsewhere.

## `sources/bpf-next/drivers/crypto/allwinner/sun4i-ss/sun4i-ss-cipher.c`
- Purpose: Implements synchronous Sun4i SS block-cipher operations for AES/DES/3DES ECB/CBC, including direct FIFO-driven SG handling and software fallback.
- Important symbols/config: `sun4i_ss_opti_poll()` handles aligned word-multiple SGs; `sun4i_ss_cipher_poll()` handles mixed SG layouts via bounce buffers; `sun4i_ss_cipher_poll_fallback()` routes unsupported requests to a fallback skcipher; algorithm entry points just set `rctx->mode`.
- Dependencies: CryptoAPI skcipher interfaces, SS register definitions from `sun4i-ss.h`, SG iterators, runtime PM, fallback transforms allocated in `sun4i_ss_cipher_init()`.
- Integration role: this is the execution backend used by the algorithm templates registered in `sun4i-ss-core.c`.
- Risks/study notes: hardware access is serialized by `ss->slock`; direct hardware path requires block-aligned lengths and often 4-byte SG alignment; IV handling saves/restores the trailing ciphertext block for CBC decrypt; keys remain copied in `op->key` and are not explicitly scrubbed on exit in visible code.

## `sources/bpf-next/drivers/crypto/allwinner/sun4i-ss/sun4i-ss-core.c`
- Purpose: Probe/remove, PM, algorithm template definition, and CryptoAPI registration for the Sun4i SS engine.
- Important symbols/config: `ss_algs[]` declares MD5/SHA1, AES/DES/3DES ECB/CBC, and optional RNG templates; `ss_variant` currently only captures SHA1 endianness differences; runtime PM uses autosuspend and keeps hardware powered only while TFMs exist.
- Dependencies: clocks, reset control, MMIO, OF match data, runtime PM, CryptoAPI registration helpers, optional debugfs.
- Integration role: `sun4i_ss_probe()` maps resources, validates clocks, initializes PM, reads a “Die ID”, binds `ss` into each template, registers algorithms, and creates debugfs stats.
- Risks/study notes: `ss_algs` is a static global array with per-instance `ss` pointers and stats, so the code appears oriented toward a single device instance; error-unwind logic is manual but straightforward; removal unregisters algorithms and disables PM but visible code does not remove debugfs entries.

## `sources/bpf-next/drivers/crypto/allwinner/sun4i-ss/sun4i-ss-hash.c`
- Purpose: Implements MD5 and SHA1 hashing over the Sun4i SS engine, including incremental update/final, import/export of partial state, and hardware padding/finalization.
- Important symbols/config: `sun4i_hash_*` family; `sun4i_req_ctx` carries buffered partial block, byte count, saved hash state, and flags `SS_HASH_UPDATE`/`SS_HASH_FINAL`; `SS_TIMEOUT` bounds polling for `SS_DATA_END`.
- Dependencies: ahash CryptoAPI, SG iterators/copy helpers, endianness helpers, runtime PM ownership established at tfm init, variant flag `sha1_in_be`.
- Integration role: used by the ahash templates from `sun4i-ss-core.c`, exposing init/update/final/finup/digest and import/export hooks to the kernel crypto layer.
- Risks/study notes: finalization is manual and sensitive to block/padding math; comments note uncertainty about when digest registers become valid and add `ndelay(1)` after completion; `sun4i_hash_export_md5()` initializes default hash words with `SHA1_H*` constants in visible code, which is suspicious for MD5 state export and worth targeted review.

## `sources/bpf-next/drivers/crypto/allwinner/sun4i-ss/sun4i-ss-prng.c`
- Purpose: Optional Sun4i SS PRNG backend implementing CryptoAPI RNG `seed` and `generate`.
- Important symbols/config: `sun4i_ss_prng_seed()` copies caller seed into `ss->seed`; `sun4i_ss_prng_generate()` programs PRNG mode, writes the current seed into key registers, reads output blocks from TX FIFO, then refreshes the seed from hardware key registers.
- Dependencies: runtime PM, shared SS spinlock, RNG algorithm registration from core.
- Integration role: adds a `stdrng` provider when `CONFIG_CRYPTO_DEV_SUN4I_SS_PRNG` is enabled.
- Risks/study notes: only full 32-bit words are emitted (`todo = (dlen / 4) * 4`), so visible code ignores tail bytes; seed material persists in `ss->seed` and is updated in place.

## `sources/bpf-next/drivers/crypto/allwinner/sun4i-ss/sun4i-ss.h`
- Purpose: Internal register map, bitfields, data structures, and function prototypes for the Sun4i SS driver.
- Important symbols/config: SS register offsets and control bits (`SS_CTL`, `SS_KEY*`, `SS_IV*`, FIFO/status macros); `struct sun4i_ss_ctx`, `sun4i_ss_alg_template`, `sun4i_tfm_ctx`, `sun4i_cipher_req_ctx`, `sun4i_req_ctx`.
- Dependencies: CryptoAPI headers for skcipher/ahash/rng, runtime PM, clocks, reset, scatterwalk.
- Integration role: shared contract across `core`, `cipher`, `hash`, and `prng` implementation files.
- Risks/study notes: `sun4i_cipher_req_ctx` intentionally keeps `fallback_req` at the end for variable request-size embedding; `sun4i_ss_ctx` includes fixed bounce buffers sized from FIFO depths, so SG linearization strategy is baked into the ABI of the private context.

## `sources/bpf-next/drivers/crypto/allwinner/sun8i-ce/Makefile`
- Purpose: Build recipe for the Sun8i Crypto Engine driver.
- Important symbols/config: always includes `sun8i-ce-core.o` and `sun8i-ce-cipher.o`; conditionally adds hash, PRNG, and TRNG objects.
- Dependencies: `CONFIG_CRYPTO_DEV_SUN8I_CE` and its feature suboptions.
- Integration role: shows Sun8i CE is modularized similarly to Sun4i SS but with more optional hardware blocks.
- Risks/study notes: feature split hints that cipher support is baseline while hash/RNG support are variant or optional extensions.

## `sources/bpf-next/drivers/crypto/allwinner/sun8i-ce/sun8i-ce-cipher.c`
- Purpose: Implements Sun8i CE skcipher offload for AES and 3DES using DMA-mapped task descriptors and `crypto_engine`, with comprehensive fallback checks.
- Important symbols/config: `sun8i_ce_cipher_need_fallback()` rejects requests with too many SGs, bad IV/length constraints, non-16-byte sizes, or non-word-aligned SG geometry; `sun8i_ce_cipher_prepare()/unprepare()` map keys, IVs, and SGs into a `ce_task`; `sun8i_ce_skencrypt()/skdecrypt()` queue work to a selected engine flow.
- Dependencies: unseen `sun8i-ce.h` types (`ce_task`, `sun8i_ce_dev`, variant tables, `sun8i_ce_run_task()`), DMA API, crypto engine framework, skcipher fallback transforms, runtime PM.
- Integration role: this is the async offload path for the Sun8i CE cipher algorithms; unlike Sun4i SS, it uses descriptor-based DMA and per-flow engines.
- Risks/study notes: fallback policy is strict and driven by hardware descriptor limits/alignment; decrypt preserves the last ciphertext block for IV restoration; keys are allocated with `GFP_DMA` and freed with `kfree_sensitive()` on exit, which is stronger key hygiene than the Sun4i SS path.
