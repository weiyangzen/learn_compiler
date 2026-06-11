## `sources/bpf-next/include/linux/rcupdate_trace.h`
Purpose: tracing-specialized RCU read-side API layered on a `srcu_struct` (`rcu_tasks_trace_srcu_struct`) and enabled by `CONFIG_TASKS_TRACE_RCU`. It exposes non-nesting (`rcu_read_lock_tasks_trace`) and task-nesting (`rcu_read_lock_trace`) reader APIs plus grace-period/callback helpers (`call_rcu_tasks_trace`, `synchronize_rcu_tasks_trace`, `rcu_barrier_tasks_trace`, `rcu_tasks_trace_expedite_current`).

Important symbols/config: lockdep integration via `rcu_try_lock_acquire`/`srcu_lock_release`, conditional `smp_mb()` ordering when `CONFIG_TASKS_TRACE_RCU_NO_MB` is not set, and per-task fields `current->trc_reader_nesting` / `trc_reader_scp`. If the feature is disabled, selected symbols still exist but `BUG()` at runtime because BPF JIT may still form their addresses.

Dependencies/integration: depends on SRCU fastpaths from `rcupdate.h`, current task state from `sched.h`, and `DEFINE_LOCK_GUARD_0` from `cleanup.h` to provide an RAII-style `rcu_tasks_trace` guard. Risk areas are memory-ordering subtleties, interrupt nesting around `trc_reader_*`, and the deliberate disabled-config `BUG()` stubs.

Study notes: distinguish the two reader APIs carefully: one returns a `srcu_ctr __percpu *` cookie, the other hides state in `task_struct` to support nesting.

## `sources/bpf-next/include/linux/rcupdate_wait.h`
Purpose: helper API for asynchronously waiting on one or more RCU grace periods without open-coding callback/completion plumbing. `struct rcu_synchronize` packages an `rcu_head`, `completion`, and debug `rcu_gp_oldstate`.

Important symbols/config: `_wait_rcu_gp` macro builds local arrays of `call_rcu_func_t` callbacks and `rcu_synchronize` state; `synchronize_rcu_mult(...)` waits for multiple grace-period domains concurrently and special-cases `CONFIG_TINY_RCU`. `cond_resched_rcu()` temporarily drops/reacquires `rcu_read_lock()` only under debug-atomic-sleep or non-preemptible-RCU builds.

Dependencies/integration: depends on core RCU callback APIs from `rcupdate.h`, task states from `sched.h`, and `completion.h`. `has_rcu_reader_blocked()` inspects `current->rcu_node_entry` only for `CONFIG_PREEMPT_RCU`, so callers must treat it as a configuration-sensitive diagnostic.

Study notes: this header is mostly orchestration macros around out-of-line helpers (`wakeme_after_rcu`, `__wait_rcu_gp`), so real behavior lives elsewhere.

## `sources/bpf-next/include/linux/rcuref.h`
Purpose: RCU-oriented reference counting API that tolerates races between readers and teardown better than plain `refcount_t`. It defines state bands (`RCUREF_MAXREF`, `RCUREF_RELEASED`, `RCUREF_DEAD`, `RCUREF_NOREF`) and inline fastpaths for get/put.

Important symbols/config: `rcuref_init()` stores `cnt - 1`, so the internal counter is “references minus one”; `rcuref_read()` maps dead/released states back to visible zero. `rcuref_get()` uses `atomic_add_negative_relaxed` and falls back to `rcuref_get_slowpath()`, while `rcuref_put()` / `rcuref_put_rcusafe()` funnel through `__rcuref_put()` with release ordering and slowpath handoff.

Dependencies/integration: depends on atomics, lockdep (`RCU_LOCKDEP_WARN`), preemption control, and `rcu_read_lock_held()`. `rcuref_put()` disables preemption so callers outside RCU-safe contexts still avoid grace-period races.

Risks/study notes: semantics are not interchangeable with `refcount_t`; the “released/dead/saturated” bands are part of correctness, and the “safe to free now” contract differs between `rcuref_put_rcusafe()` and `rcuref_put()`.

## `sources/bpf-next/include/linux/rcutiny.h`
Purpose: Tiny RCU implementation header for single-CPU/minimal configurations. It provides reduced versions of grace-period state tracking, quiescent-state reporting, and hotplug/stall helpers.

Important symbols/config: `struct rcu_gp_oldstate` carries only `rgos_norm`, and `NUM_ACTIVE_RCU_POLL_FULL_OLDSTATE` is only 2 versus Tree RCU’s 4. Many functions are trivial wrappers or no-ops (`cond_synchronize_rcu()`, `rcu_needs_cpu()`, hotplug hooks), reflecting the single-CPU model.

Dependencies/integration: uses `HZ`, task context-switch hooks, and `rcu_tasks_qs(current, preempt)` from broader RCU/task-RCU code. It exports the same API surface as tree RCU so higher layers can compile against a common interface.

Risks/study notes: many semantics are intentionally degenerate here; when comparing behavior with `rcutree.h`, avoid assuming stall detection, virtualization hooks, or hotplug behavior are equivalent.

## `sources/bpf-next/include/linux/rcutree.h`
Purpose: public interface for hierarchical/tree-based RCU implementations on larger systems. It declares scheduler, expedited GP, polling, hotplug, and boot-state entry points.

Important symbols/config: `struct rcu_gp_oldstate` tracks normal and expedited GP tokens (`rgos_norm`, `rgos_exp`), and `same_state_synchronize_rcu_full()` compares both. `CONFIG_PROVE_RCU` gates `rcu_irq_exit_check_preempt()`, and `CONFIG_HOTPLUG_CPU` controls whether some CPU callbacks are real functions or `NULL` macros.

Dependencies/integration: coupled to scheduler context-switch paths, CPU hotplug, boot lifecycle, and RCU polling APIs used by generic wait helpers. This is the “full” counterpart to `rcutiny.h`; common code must tolerate both headers presenting the same logical API with different implementation costs.

Study notes: this header is declaration-heavy; useful follow-up is mapping each symbol to its call sites in scheduler/hotplug code.

## `sources/bpf-next/include/linux/rcuwait.h`
Purpose: lightweight single-waiter wait primitive using RCU-protected task pointer publication. It provides setup/teardown helpers and wait-event macros analogous to waitqueues.

Important symbols/config: `struct rcuwait` is assumed to contain only `task`; `prepare_to_rcuwait()` publishes `current` with `rcu_assign_pointer`, and `rcuwait_active()` reads it with `rcu_access_pointer`. The core macro `___rcuwait_wait_event` sets task state, checks the condition/signal, executes a sleep command, then calls `finish_rcuwait()`.

Dependencies/integration: depends on scheduler state handling, signal checks, and an out-of-line `rcuwait_wake_up()` whose barrier pairing is referenced in comments. It is suitable when callers serialize around wait registration themselves, not as a general multi-waiter queue.

Risks/study notes: the header explicitly says there is no built-in serialization; misuse around `task` publication/wakeup races is the main hazard.

## `sources/bpf-next/include/linux/rcuwait_api.h`
Purpose: pure wrapper header that re-exports `<linux/rcuwait.h>`, likely for generated UAPI/API-surface consistency. No additional symbols or policy.

Dependencies/integration: consumers including `rcuwait_api.h` get the exact kernel-internal rcuwait API. Study note: nothing to analyze beyond include indirection.

## `sources/bpf-next/include/linux/reboot-mode.h`
Purpose: registration interface for reboot-mode drivers that write a magic value to persistent hardware before reboot. `struct reboot_mode_driver` combines device ownership, list linkage, a `write()` op, and a reboot notifier.

Dependencies/integration: integrates with device model and reboot notifier chain; managed and unmanaged registration helpers are declared. Risk is mainly lifecycle ordering: driver code must ensure the `write()` callback and storage backing remain valid until unregister.

Study notes: this header is narrowly scoped; real policy about when reboot mode is written lives in the implementation.

## `sources/bpf-next/include/linux/reboot.h`
Purpose: central kernel reboot/poweroff/restart declarations plus the newer sys-off handler API. It defines reboot modes/types, notifier registration, architecture hooks, orderly shutdown helpers, and hardware-protection triggers.

Important symbols/config: `enum reboot_mode`, `enum reboot_type`, `enum sys_off_mode`, `struct sys_off_data`, and sys-off priorities (`SYS_OFF_PRIO_*`) shape most integration. `register_sys_off_handler()`/`devm_register_*` abstract restart/poweroff handlers with sleepability determined by mode comments.

Dependencies/integration: depends on notifier infrastructure, device-managed registration, arch-specific `machine_*` hooks, and firmware/platform shutdown code. The header is also the public contract for emergency paths like `emergency_restart()` and `hw_protection_trigger()`.

Risks/study notes: pay attention to sleepability constraints in sys-off modes and to the separation between prepare-vs-final restart/poweroff phases.

## `sources/bpf-next/include/linux/reciprocal_div.h`
Purpose: helper types and APIs for replacing division by mostly invariant 32-bit divisors with reciprocal-multiply sequences. This is performance infrastructure, especially relevant to code generation/JIT paths.

Important symbols/config: `struct reciprocal_value` plus `reciprocal_divide()` implement the basic algorithm; `struct reciprocal_value_adv` / `reciprocal_value_adv()` expose a more complex encoding for reduced operation count. The comments explicitly target JIT divide codegen and note a special-case exclusion for divisors `>= 1U << 31`.

Dependencies/integration: requires 64-bit multiplication (`u64`) and out-of-line reciprocal precomputation. ABI/tooling relevance is high for BPF JIT or other binary emitters that want predictable divide lowering.

Risks/study notes: advanced mode has sharp preconditions (`prec`, wide multiplier handling, pre-shift logic). Treat the pseudo-code comment as part of the API contract.

## `sources/bpf-next/include/linux/ref_tracker.h`
Purpose: optional debug facility for tracking reference acquisition/release provenance and quarantining dead trackers. `struct ref_tracker_dir` is conditionally populated only under `CONFIG_REF_TRACKER`.

Important symbols/config: live state includes lock, active/quarantine lists, `untracked`/`no_tracker` counters, class name, and `quarantine_avail`. `ref_tracker_dir_init()` initializes debugfs exposure and calls `stack_depot_init()` for stack recording.

Dependencies/integration: depends on refcounting, spinlocks, list management, and stack depot; debugfs helpers become no-ops without `CONFIG_DEBUG_FS`. Under `!CONFIG_REF_TRACKER`, all APIs collapse to inert inline stubs returning success/zero.

Risks/study notes: because the entire struct layout changes with config, code must not access fields outside the guarded APIs. The quarantine concept suggests use-after-free/leak diagnostics rather than runtime ownership enforcement.

## `sources/bpf-next/include/linux/refcount.h`
Purpose: hardened reference-count API specialized from `atomic_t`, with saturation instead of wraparound and carefully documented memory-ordering semantics. It is the kernel’s general safer replacement for ad hoc atomic refcounts.

Important symbols/config: `REFCOUNT_SATURATED`, `enum refcount_saturation_type`, and warning hook `refcount_warn_saturate()` define the failure model. Inline ops cover set/read, increment/add variants, not-zero acquire variants for `SLAB_TYPESAFE_BY_RCU` patterns, and decrement/subtract variants with release and acquire-on-zero semantics.

Dependencies/integration: built atop atomic primitives and `refcount_types.h`; APIs are designed to compose with locks, RCU, and alloc/free reuse rules. Several higher-level helpers (`refcount_dec_and_lock*`) are declared out of line.

Risks/study notes: this header’s top comment is essential. The saturation model is intentionally racy-but-safe within bounded assumptions; callers must choose acquire variants when object memory reuse is possible.

## `sources/bpf-next/include/linux/refcount_api.h`
Purpose: compatibility wrapper that only includes `<linux/refcount.h>`. No extra symbols.

Integration/study notes: likely exists for generated API exposure symmetry. Nothing beyond include indirection is visible here.

## `sources/bpf-next/include/linux/refcount_types.h`
Purpose: type definition layer for `refcount_t`. It declares `struct refcount_struct { atomic_t refs; }`.

Dependencies/integration: included by `refcount.h` and any code that needs the opaque type without full helpers. Study note: all behavior lives in `refcount.h`; this file is just the storage contract.

## `sources/bpf-next/include/linux/regmap.h`
Purpose: massive public API for the generic register-map subsystem used by drivers to abstract register IO, caching, endianness, field extraction, paging/ranges, and IRQ chips. It is a core driver-framework header.

Important symbols/config: `struct regmap_config`, `struct regmap_bus`, `struct regmap_range_cfg`, `struct reg_field`, `struct regmap_irq_chip`, and many init macros (`regmap_init_*`, `devm_regmap_init_*`) are the main contract. Polling helpers (`regmap_read_poll_timeout*`, `regmap_field_read_poll_timeout`) and convenience wrappers around `regmap_update_bits_base()` are important inline surfaces.

Dependencies/integration: spans many bus types (I2C/SPI/MDIO/SPMI/MMIO/SDW/I3C/FSI/etc.), lockdep, runtime PM, cache backends, irqdomain, and field/IRQ helper subsystems. Under `!CONFIG_REGMAP`, much of the API remains as `WARN_ONCE` stubs so generic code still links but fails loudly.

Risks/study notes: this header mixes configuration, execution, field, and IRQ abstractions; understanding a driver usually starts from its `regmap_config` and whether it relies on cache, custom read/write callbacks, or `regmap_irq_chip`. The disabled-config stubs are runtime-error prone if generic paths are miswired.

## `sources/bpf-next/include/linux/regset.h`
Purpose: architecture-neutral interface for exposing per-thread register sets to ptrace/core-dump code. It defines buffer helpers, regset callback types, regset descriptors, and view selection.

Important symbols/config: `struct membuf` with `membuf_zero/write/store`, `struct user_regset`, `struct user_regset_view`, and callback typedefs (`active`, `regset_get`, `set`, `writeback`). Copy helpers `user_regset_copyin()` and `copy_regset_from_user()` enforce the core alignment/offset contract.

Dependencies/integration: depends on `task_struct`, ELF note conventions, `uaccess`, and architecture-specific implementations of `task_user_regset_view()` and regset callbacks. Core dump/ptrace code uses `core_note_type`/`core_note_name` and `USER_REGSET_NOTE_TYPE()` to serialize ABI-visible register data.

Risks/study notes: comments explicitly limit safe targets to current or fully stopped/traced tasks. This is ABI-sensitive code; padding/default-state behavior matters for backward compatibility.

## `sources/bpf-next/include/linux/regulator/act8865.h`
Purpose: platform-data definitions for Active-Semi ACT8600/ACT8865/ACT8846 PMIC regulator drivers. It enumerates regulator IDs per chip family and bundles per-regulator init data.

Important symbols/config: chip IDs (`ACT8600`, `ACT8865`, `ACT8846`), per-rail enums, `struct act8865_regulator_data`, and `struct act8865_platform_data`. Integration is through classic board/platform registration rather than DT-only discovery.

Risks/study notes: multiple chip families share one header but have distinct ID spaces, so driver/users must match the correct enum set.

## `sources/bpf-next/include/linux/regulator/arizona-ldo1.h`
Purpose: minimal platform data for Arizona LDO1 regulator blocks. `struct arizona_ldo1_pdata` only carries `const struct regulator_init_data *init_data`.

Integration/study notes: this is a thin configuration carrier for the regulator core. No behavior is visible here.

## `sources/bpf-next/include/linux/regulator/arizona-micsupp.h`
Purpose: same pattern as `arizona-ldo1.h`, but for the Arizona microphone-supply regulator. The only exposed datum is `init_data`.

Study notes: tiny board-data shim; real semantics are in the driver and regulator core.

## `sources/bpf-next/include/linux/regulator/consumer.h`
Purpose: public consumer-side API of the regulator framework for device drivers. It defines operating modes, error flags, bulk acquisition structures, and the full acquisition/enable/voltage/current/load/notifier API surface.

Important symbols/config: `REGULATOR_MODE_*`, `REGULATOR_ERROR_*`, `struct regulator_bulk_data`, and many `regulator_*` / `devm_regulator_*` helpers. OF-aware getters are additionally gated by `CONFIG_OF && CONFIG_REGULATOR`.

Dependencies/integration: depends on regulator core types, suspend states, notifier chains, regmap access, and device-managed resource patterns. Under `!CONFIG_REGULATOR`, most functions degrade to stubs returning success, `-ENODEV`, or inert defaults so consumer drivers can still build.

Risks/study notes: stub semantics matter; drivers must not mistake a `NULL`/stubbed regulator path for actual hardware enablement. Bulk APIs cache per-supply return codes in `regulator_bulk_data.ret`, which is easy to overlook.

## `sources/bpf-next/include/linux/regulator/coupler.h`
Purpose: extension API for coupling multiple regulators whose voltages must be balanced together. It lets custom couplers plug attach/detach/balance logic into the regulator core.

Important symbols/config: `struct regulator_coupler` and helpers like `regulator_check_consumers()`, `regulator_set_voltage_rdev()`, and `regulator_do_balance_voltage()`. `balance_voltage()` runs while coupled regulators are held under the consumer lock.

Dependencies/integration: tightly coupled to `struct regulator_dev` internals and suspend-state-aware balancing. Under `!CONFIG_REGULATOR`, helpers stub out to `-EINVAL`/0.

Risks/study notes: coupler callbacks own correctness for cross-rail constraints; the header explicitly says generic balancing is only used if no custom callback is supplied.

## `sources/bpf-next/include/linux/regulator/da9121.h`
Purpose: platform data for DA9121/DA9130/DA9217/DA9122/DA9131/DA9220/DA9132 buck regulators. It describes how many bucks exist and their per-buck GPIO/DT/init-data attachments.

Important symbols/config: `DA9121_IDX_*`, `DA9121_IDX_MAX`, and `struct da9121_pdata` arrays indexed per buck. Dependencies include GPIO descriptors and `device_node`.

Study notes: despite multiple chip variants in comments, this header only exposes a generic “buck count plus arrays” contract.

## `sources/bpf-next/include/linux/regulator/da9211.h`
Purpose: platform data for DA9211/12/13/14/15 and DA9223/24/25 variants. It records chip ID and per-buck configuration for either a single 4-phase or dual 2-phase setup.

Important symbols/config: `enum da9211_chip_id`, `DA9211_MAX_REGULATORS`, and `struct da9211_pdata.num_buck` comment describing topology. Integration mirrors the DA9121 header with GPIO, OF node, and `regulator_init_data` arrays.

Risks/study notes: `num_buck` encodes topology semantics, not just count; driver behavior likely differs substantially between 1 and 2.

## `sources/bpf-next/include/linux/regulator/db8500-prcmu.h`
Purpose: enum-only header defining regulator IDs for DB8500 PRCMU power domains/switches. It is effectively a stable index list for platform/driver coordination.

Study notes: there are no structs or helpers, just an ID namespace ending in `DB8500_NUM_REGULATORS`.

## `sources/bpf-next/include/linux/regulator/driver.h`
Purpose: provider-side regulator framework header for PMIC/regulator drivers. It defines regulator operations, descriptors, runtime device objects, IRQ helper infrastructure, and many helper implementations for common regmap-backed regulators.

Important symbols/config: `struct regulator_ops`, `struct regulator_desc`, `struct regulator_config`, `struct regulator_dev`, `struct regulator_irq_desc`, and `struct coupling_desc`. Helper APIs such as `regulator_register()`, `regulator_enable_regmap()`, `regulator_map_voltage_*()`, and IRQ notification helpers are central integration points.

Dependencies/integration: builds on device core, notifier chains, consumer-facing enums, `regmap`, GPIO descriptors, workqueues, and coupling infrastructure. This header is the bridge between chip-specific drivers and the generic regulator core.

Risks/study notes: many descriptor fields are mutually dependent (`vsel_*`, linear tables/ranges, enable polarity, bypass, active discharge, ramp tables). Misconfigured descriptor metadata can produce silent voltage-selection bugs even when ops are generic.

## `sources/bpf-next/include/linux/regulator/fan53555.h`
Purpose: platform-data contract for FAN53555 regulators. It exposes VSEL bank IDs, slew-rate encoding values, and `struct fan53555_platform_data`.

Important symbols/config: `sleep_vsel_id`, `slew_rate`, and `regulator_init_data *regulator`. The slew-rate enum directly maps register bin values to documented mV/us rates.

Study notes: the encoding comments are part of the value contract; users must pass enum values, not raw physical rates.

## `sources/bpf-next/include/linux/regulator/fixed.h`
Purpose: configuration for fixed-voltage regulators and a helper to register always-on dummy fixed supplies. `struct fixed_voltage_config` describes voltage, input supply, delays, boot state, and init data.

Dependencies/integration: depends on `regulator_init_data` and optional `regulator_register_always_on()` when `CONFIG_REGULATOR` is enabled. `regulator_register_fixed` is just a macro specialization for a “fixed-dummy” always-on rail.

Risks/study notes: this is board/platform-facing API; the helper returns `NULL` when regulator support is disabled, so call sites need to tolerate that.

## `sources/bpf-next/include/linux/regulator/gpio-regulator.h`
Purpose: platform-data API for regulators whose voltage/current selection is driven by GPIO combinations. It defines per-state GPIO bitfields and overall regulator wiring/configuration.

Important symbols/config: `struct gpio_regulator_state` maps a value to a GPIO bitfield, while `struct gpio_regulator_config` defines supply names, boot enable state, GPIO flags/count, list of states, regulator type, and init data. Uses `enum regulator_type` from the provider framework.

Risks/study notes: the `gpios` field is positional bit encoding, so order of GPIOs in the owning driver/platform setup is part of the ABI.

## `sources/bpf-next/include/linux/regulator/lp3971.h`
Purpose: platform-data definitions for LP3971 PMIC regulators. It provides numeric IDs for five LDOs and three DCDCs plus per-subdevice configuration structures.

Integration/study notes: classic board-data shape: `lp3971_regulator_subdev{id, initdata}` and `lp3971_platform_data{num_regulators, regulators}`. No DT-specific helpers are shown.

## `sources/bpf-next/include/linux/regulator/lp3972.h`
Purpose: same pattern as LP3971 but for LP3972. It defines rail IDs and platform-data containers.

Study notes: IDs match the same 5-LDO/3-DCDC layout; users must keep chip/header pairing correct.

## `sources/bpf-next/include/linux/regulator/lp872x.h`
Purpose: platform-data and small constants for LP8720/LP8725 regulators with optional DVS and enable GPIO support. It encodes chip-specific enable delays and a combined ID space.

Important symbols/config: `enum lp872x_regulator_id`, `struct lp872x_dvs`, `struct lp872x_regulator_data`, and `struct lp872x_platform_data`. `general_config` plus `update_config` suggest optional register override at probe time.

Risks/study notes: the combined enum has two bases (`LP8720_ID_BASE`, `LP8725_ID_BASE`) in one namespace; driver code must interpret IDs in light of the detected chip.

## `sources/bpf-next/include/linux/regulator/machine.h`
Purpose: machine/board-side configuration interface for the regulator framework. It defines consumer constraints, suspend-state behavior, notification limits, and consumer-supply mappings.

Important symbols/config: operation flags (`REGULATOR_CHANGE_*`), suspend directives, `enum regulator_active_discharge`, `struct regulator_state`, `struct notification_limit`, `struct regulation_constraints`, `struct regulator_consumer_supply`, and `struct regulator_init_data`. Constraint flags like `always_on`, `boot_on`, `apply_uV`, and detection/protection bits drive core policy.

Dependencies/integration: used by both provider registration and board/DT parsing layers; it bridges machine policy into the generic regulator core. `regulator_has_full_constraints()` is a notable global policy switch.

Risks/study notes: `regulation_constraints` is dense and easy to misconfigure; especially important are voltage/current bounds, valid ops mask, and suspend states because they directly gate consumer behavior.

## `sources/bpf-next/include/linux/regulator/max1586.h`
Purpose: platform-data header for Maxim 1586 regulators. It defines rail IDs, precomputed gain constants for the V3 rail, and per-subdevice plus top-level platform data.

Important symbols/config: `v3_gain` is a scaled analog configuration parameter derived from resistor values; comments document the formula and expected range. Integration is via `max1586_subdev_data` entries containing name and init data.

Study notes: unlike many regulator headers, this one exposes board-analog calibration data, not just logical rail enumeration.

## `sources/bpf-next/include/linux/regulator/max8649.h`
Purpose: platform data for MAX8649 regulators, exposing external clock selection, ramp timing, and mode bits. `struct max8649_platform_data` is mostly packed bitfields plus one `regulator_init_data *`.

Risks/study notes: the bitfield layout mirrors hardware configuration choices; cross-checking driver expectations for `mode`, `extclk`, and `ramp_down` is important because type safety is low.

## `sources/bpf-next/include/linux/regulator/max8660.h`
Purpose: platform-data API for MAX8660/8661 multi-rail regulators. It enumerates outputs, per-subdevice descriptors, and a top-level flag indicating whether EN34 is forced high.

Study notes: `en34_is_high` changes whether some rails can be software enabled/disabled, so it is not just descriptive metadata.

## `sources/bpf-next/include/linux/regulator/max8952.h`
Purpose: board-data definitions for MAX8952 DVS-capable regulators. It provides enumerations for DVS modes, a dense voltage-selector table from 770mV to 1400mV, sync frequencies, ramp speeds, and top-level platform data.

Important symbols/config: `MAX8952_NUM_DVS_MODE` and `struct max8952_platform_data` with `default_mode`, `dvs_mode[]`, `sync_freq`, `ramp_speed`, and `reg_data`. ABI-wise, the large DVS enum gives stable symbolic names for hardware-settable voltages.

Study notes: mode array contents are selector enums, not raw microvolts.

## `sources/bpf-next/include/linux/regulator/max8973-regulator.h`
Purpose: configuration header for MAX8973 regulator driver. It exposes OR-able control flags plus `struct max8973_regulator_platform_data`.

Important symbols/config: control flags cover remote sense, slew behavior, discharge, bias, pull-down, frequency shift, clock-advance trip behavior, and inductor tuning. Platform data also includes thermal warning level, external enable control, and default DVS state.

Risks/study notes: the control flag namespace mixes independent booleans with encoded multi-bit fields; callers must OR only one value from each encoded group.

## `sources/bpf-next/include/linux/regulator/mt6311.h`
Purpose: simple MediaTek MT6311 regulator ID/revision header. It defines two regulator IDs and three chip revision code constants.

Study notes: there are no structs or helpers; this is a shared ID/register-constant namespace.

## `sources/bpf-next/include/linux/regulator/mt6315-regulator.h`
Purpose: MediaTek MT6315 register/ID definition header for provider drivers. It defines package variants (`MT6315_RP/PP/SP`), four buck IDs, and a focused set of register offsets and protection keys.

Integration/study notes: this is driver-facing silicon metadata rather than generic regulator framework API. The presence of protection keys implies write-unlock sequences in the implementation.

## `sources/bpf-next/include/linux/regulator/mt6323-regulator.h`
Purpose: enum-only ID namespace for MT6323 regulators. It lists bucks/LDOs and exposes `MT6323_MAX_REGULATOR`.

Study notes: the enum preserves some hardware numbering gaps (`VIO28 = 9`), which likely matters when indexing descriptor tables.

## `sources/bpf-next/include/linux/regulator/mt6331-regulator.h`
Purpose: enum-only regulator ID list for MT6331. It covers both buck and LDO rails and ends with `MT6331_ID_VREG_MAX`.

Study notes: intended as stable indices for tables in the actual driver.

## `sources/bpf-next/include/linux/regulator/mt6332-regulator.h`
Purpose: enum-only regulator ID list for MT6332, with six bucks and five LDO-related outputs.

Study notes: as with other MediaTek headers, values are likely used as descriptor indexes and DT match identifiers in the implementation.

## `sources/bpf-next/include/linux/regulator/mt6357-regulator.h`
Purpose: enum-only ID namespace for MT6357 rails. It groups buck IDs first, then LDO IDs, then `MT6357_ID_RG_MAX`.

Study notes: this is purely shared naming/index metadata.

## `sources/bpf-next/include/linux/regulator/mt6358-regulator.h`
Purpose: dual-chip ID namespace header covering both MT6358 and MT6366 regulators. It exports two separate enums and matching `*_MAX_REGULATOR` macros.

Risks/study notes: both chips live in one file but have different rail inventories; table code must choose the correct max and enum space.

## `sources/bpf-next/include/linux/regulator/mt6359-regulator.h`
Purpose: enum-only ID list for MT6359 rails, including SSHUB-specific aliases (`MT6359_ID_VGPU11_SSHUB = MT6359_ID_VCORE_SSHUB`). It ends with `MT6359_MAX_REGULATOR`.

Study notes: the alias indicates one silicon index/name is reused for different domain naming contexts.

## `sources/bpf-next/include/linux/regulator/mt6363-regulator.h`
Purpose: large MediaTek MT6363 silicon definition header for regulator driver implementation. It provides register addresses, bit positions, and masks for buck/LDO enable, low-power mode, voltage selectors, FCCM, watchdog debug, protection, and ISINK control.

Important symbols/config: hundreds of `MT6363_RG_*` / `MT6363_*_ADDR` / `*_MASK` / `*_BIT` macros; includes `<linux/bits.h>` for `GENMASK`. This file is ABI/binary-tooling relevant because it codifies the raw register map the driver will emit.

Dependencies/integration: intended for a regmap-backed driver or similar low-level PMIC access layer. The presence of SSHUB-specific enable/VOSEL registers and separate VOCAL/VOSEL fields suggests complex domain-specific control paths.

Risks/study notes: this header is pure hardware map, so correctness hinges on exact macro values. It is best studied alongside the driver’s descriptor tables and regmap update calls.

## `sources/bpf-next/include/linux/regulator/mt6380-regulator.h`
Purpose: enum-only ID namespace for MT6380 regulators, ending in `MT6380_MAX_REGULATOR`.

Study notes: simple shared constants for driver tables.

## `sources/bpf-next/include/linux/regulator/mt6397-regulator.h`
Purpose: enum-only ID namespace for MT6397 regulators plus chip ID constants (`0x97`, `0x91`). The enum includes preserved hardware numbering (`VIO18 = 7`).

Study notes: likely used by probe code to branch on silicon version and build rail descriptor tables.

## `sources/bpf-next/include/linux/regulator/of_regulator.h`
Purpose: Open Firmware helper API for parsing regulator nodes and matching DT children to driver expectations. `struct of_regulator_match` packages match name, driver data, parsed init data, OF node, and optional descriptor.

Dependencies/integration: `of_get_regulator_init_data()` and `of_regulator_match()` are available only with `CONFIG_OF`; otherwise stubs return `NULL`/0. This header sits between DT parsing and `regulator_register()` setup.

Risks/study notes: `of_regulator_match()` returning 0 in stub builds means callers must separately understand whether OF is enabled, not treat zero as proof of matched regulators.
