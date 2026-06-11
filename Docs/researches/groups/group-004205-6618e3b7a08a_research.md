## `sources/bpf-next/security/tomoyo/network.c`
Implements TOMOYO network policy parsing, matching, auditing, and LSM-facing permission helpers for inet/unix sockets. Key pieces are `tomoyo_parse_ipaddr_union`, ACL dedupe/merge helpers, protocol/operation-to-MAC lookup tables (`tomoyo_inet2mac`, `tomoyo_unix2mac`), and the exported permission entry points for `bind`, `connect`, `listen`, and datagram `sendmsg`; it depends heavily on TOMOYO core types/functions from `common.h`, kernel socket structs, and `tomoyo_encode2()` for UNIX path logging. Integration-wise this is the network enforcement layer used by hooks in `tomoyo.c`; risks/study notes: raw sockets overload `port` with protocol, UNIX names may be abstract/non-NUL-terminated, and policy semantics depend on bitmaps plus address/number unions.

## `sources/bpf-next/security/tomoyo/realpath.c`
Provides path canonicalization and escaping utilities used by TOMOYO policy and audit code. Important symbols are `tomoyo_encode2`/`tomoyo_encode` for octal escaping, `tomoyo_realpath_from_path`, and helpers that choose absolute vs local naming (`d_absolute_path`, `dentry_path_raw`, procfs/self rewriting, filesystem/device prefixes); dependencies are VFS path helpers, procfs namespace APIs, and `tomoyo_warn_oom`. Integration role is to turn kernel dentries/paths into stable policy strings; risks/study notes: repeated buffer growth loop, special handling for non-rename filesystems and pseudo-files (`d_dname`), and encoded output is allocation-backed so callers must free.

## `sources/bpf-next/security/tomoyo/securityfs_if.c`
Defines TOMOYO’s `securityfs` control plane under `/sys/kernel/security/tomoyo/`, including the writable `self_domain` interface. Core items are `tomoyo_write_self`/`tomoyo_read_self`, generic control-file wrappers (`tomoyo_open`, `tomoyo_read`, `tomoyo_write`, etc.), and `tomoyo_interface_init` creating named control files keyed by small integer IDs. It depends on TOMOYO control-buffer helpers and `securityfs`; integration-wise this is the userspace administration surface. Risks/study notes: `self_domain` performs live domain reassignment with refcount updates, permission is checked via a manual task ACL path, and interface creation is gated on `tomoyo_enabled` plus current domain being `tomoyo_kernel_domain`.

## `sources/bpf-next/security/tomoyo/tomoyo.c`
Registers TOMOYO as an LSM and wires kernel hook callbacks to TOMOYO permission functions. Important symbols are `tomoyo_domain`, task-domain lifecycle handlers (`tomoyo_task_alloc/free`, `tomoyo_cred_prepare`, exec transition helpers), the `tomoyo_hooks` array, `tomoyo_blob_sizes`, `DEFINE_SRCU(tomoyo_ss)`, and `DEFINE_LSM(tomoyo)`. Dependencies are the LSM framework, `common.h`, and many TOMOYO permission helpers; integration role is the central hook-registration and per-task security blob ownership point. Risks/study notes: exec transition state uses `old_domain_info` refcounts carefully, many path hooks construct transient `struct path` views, and `initcall_fs = tomoyo_interface_init` couples LSM registration with the securityfs interface.

## `sources/bpf-next/security/tomoyo/util.c`
Holds TOMOYO shared utilities for parsing policy text, validating names/patterns, hashing path info, profile-mode lookup, and quota accounting. Important symbols include `tomoyo_permstr`, token/union parsers, `tomoyo_correct_*` validators, path-pattern matching engine (`tomoyo_file_matches_pattern*`, `tomoyo_path_matches_pattern*`), `tomoyo_fill_path_info`, `tomoyo_get_mode`, `tomoyo_init_request_info`, and `tomoyo_domain_quota_is_ok`. Dependencies are TOMOYO core structs/lists/profiles plus kernel string/time/hash helpers; integration role is “policy language runtime” used across file/network/task subsystems. Risks/study notes: matching semantics are nontrivial (`\*`, `\@`, `\-`, `/\{...\}/`), some ACL-perm reads intentionally race under SRCU for quota estimation, and normalization/validation rules materially define policy syntax.

## `sources/bpf-next/security/yama/Kconfig`
Adds `CONFIG_SECURITY_YAMA`, a bool LSM option gated by `SECURITY` and defaulting to `n`. It documents Yama as a stackable DAC-hardening module focused on ptrace restrictions and points to `Documentation/admin-guide/LSM/Yama.rst`. Integration role is purely build/config selection; study note: it is intentionally optional and stackable with other LSMs.

## `sources/bpf-next/security/yama/Makefile`
Build glue for Yama: `obj-$(CONFIG_SECURITY_YAMA) := yama.o` with `yama-y := yama_lsm.o`. This means the subsystem is a single-object aggregation around `yama_lsm.c`; study note: no auxiliary objects or compat layers are present here.

## `sources/bpf-next/security/yama/yama_lsm.c`
Implements Yama’s ptrace policy LSM. Key symbols are the scope constants and `ptrace_scope`, the `ptrace_relation` exception list managed with RCU/workqueue cleanup, `PR_SET_PTRACER` handling in `yama_task_prctl`, ancestry checks (`task_is_descendant`, `ptracer_exception_found`), enforcement hooks (`yama_ptrace_access_check`, `yama_ptrace_traceme`), sysctl registration, and `DEFINE_LSM(yama)`. Dependencies are LSM hooks, task/workqueue/sysctl APIs, capability checks, and task lifetime rules; integration role is narrow but security-critical ptrace mediation. Risks/study notes: relation invalidation is asynchronous, audit reporting is deferred via task_work because cmdline lookup can sleep, and sysctl writes are capability-gated with monotonic “max scope” locking.

## `sources/bpf-next/sound/Kconfig`
Top-level sound-subsystem Kconfig. It exposes `SOUND`, `SND` (ALSA), legacy OSS preclaim behavior, and pulls in many per-arch/per-bus sub-Kconfigs plus the standalone `AC97_BUS` helper. Integration role is global build topology; study note: `AC97_BUS` exists specifically to avoid hard dependencies between unrelated drivers sharing the bus.

## `sources/bpf-next/sound/Makefile`
Top-level sound build routing. It builds `soundcore.o` under `CONFIG_SOUND`, conditionally descends into ALSA/OSS subdirs, keeps `ac97_bus.o` buildable even without full sound enablement, and adds `last.o` only for built-in ALSA (`CONFIG_SND=y`). Integration note: this file defines subsystem composition and a few important built-in ordering assumptions.

## `sources/bpf-next/sound/ac97/Kconfig`
Defines the newer AC97 bus framework knobs: `AC97_BUS_NEW` and optional `AC97_BUS_COMPAT`. Purpose is to separate the new AC97 controller/codec bus model from the legacy `AC97_BUS`; study note: compat support is only allowed when the new bus is enabled and the legacy bus is not.

## `sources/bpf-next/sound/ac97/Makefile`
Builds the new AC97 bus module `ac97.o` from `bus.o` and `codec.o`, with `snd_ac97_compat.o` added when `CONFIG_AC97_BUS_COMPAT` is on. Integration role is straightforward composition of the new bus core and optional compatibility layer.

## `sources/bpf-next/sound/ac97/ac97_core.h`
Small internal header exposing `snd_ac97_bus_scan_one()` and inline `ac97_ids_match()`. It is shared by bus and compat code; ABI-wise it codifies the vendor-ID matching rule via masked equality.

## `sources/bpf-next/sound/ac97/bus.c`
Implements the new AC97 controller/codec bus. Important symbols are controller registration (`snd_ac97_controller_register/unregister`), codec-driver registration, codec discovery (`snd_ac97_bus_scan_one`, `ac97_bus_scan`, `ac97_codec_add`), sysfs reset attributes, PM/clock sequencing, and `ac97_bus_type` with match/probe/remove callbacks. Dependencies include device model, OF matching, runtime PM, clocks, AC97 controller ops, and codec driver ID tables; integration role is the core bus that auto-creates codec devices behind an AC97 controller. Risks/study notes: controller and codec lifetimes are intertwined via device release callbacks, unbound-controller stubs prevent UAF-like dereferences after unregister, and probe/remove must keep PM and clock state balanced.

## `sources/bpf-next/sound/ac97/codec.c`
This file currently only includes headers and has no implementation. Its role appears to be a placeholder or compilation anchor for future/common AC97 codec-side code; study note: all real logic in this subset lives in `bus.c` and `snd_ac97_compat.c`.

## `sources/bpf-next/sound/ac97/snd_ac97_compat.c`
Bridges the new AC97 bus model to the legacy `struct snd_ac97` interface. Important symbols are `snd_ac97_compat_alloc/release`, the compat `snd_ac97_bus_ops`, and the compat implementation of `snd_ac97_reset` that reuses `snd_ac97_bus_scan_one()` and masked ID matching. Dependencies are legacy ALSA AC97 types plus new `ac97_controller`/`ac97_codec_device`; integration role is migration support for older codec drivers. Risks/study notes: compat objects are real devices with their own release callback, and behavior after controller removal is mediated by `ac97_unbound_ctrl`.

## `sources/bpf-next/sound/ac97_bus.c`
Legacy AC97 bus implementation. It provides the old `ac97_bus_type` and a standalone `snd_ac97_reset()` that reads vendor IDs directly through `snd_ac97_bus_ops`; integration role is compatibility for older drivers outside the new AC97 framework. Study note: unlike `sound/ac97/bus.c`, this file is minimal and does not model controllers/codecs as separate device objects.

## `sources/bpf-next/sound/aoa/Kconfig`
Top-level Apple Onboard Audio menu. It defines `SND_AOA`, depends on `PPC_PMAC`, selects `SND_PCM`, and includes fabric/codec/soundbus submenus. Integration role is feature gating for the PowerMac-specific AOA stack.

## `sources/bpf-next/sound/aoa/Makefile`
Builds AOA pieces: `core/`, `fabrics/`, `codecs/`, and conditionally `soundbus/`. Integration note: `soundbus` can be enabled independently only when `CONFIG_SND_AOA_SOUNDBUS` is selected.

## `sources/bpf-next/sound/aoa/aoa-gpio.h`
Defines the GPIO abstraction used by AOA fabrics/codecs. Important symbols are `struct gpio_methods`, `struct gpio_notification`, `struct gpio_runtime`, and `enum notify_type`; they abstract amp muting, reset, detection, and asynchronous notifications. Integration role is the contract implemented by `gpio-feature.c` and `gpio-pmf.c`; study note: notifications are explicitly process-context via delayed work.

## `sources/bpf-next/sound/aoa/aoa.h`
Public AOA core header. It defines `struct aoa_codec`, `struct aoa_fabric`, ALSA helper exports, and GPIO-method externs, establishing the plugin model between codecs, the active fabric, and soundbus devices. Integration-wise this is the central interface contract; study note: comments spell out ownership/refcount assumptions and the “single-card / one active fabric” design bias.

## `sources/bpf-next/sound/aoa/codecs/Kconfig`
Defines selectable AOA codec drivers: `SND_AOA_ONYX`, `SND_AOA_TAS`, and `SND_AOA_TOONIE`. Dependencies are mostly I2C/PowerMac-specific for Onyx/TAS; integration role is codec-level feature selection.

## `sources/bpf-next/sound/aoa/codecs/Makefile`
Maps each codec config option to its module object (`snd-aoa-codec-onyx`, `...-tas`, `...-toonie`). Straight build glue; no special ordering or generated code.

## `sources/bpf-next/sound/aoa/codecs/onyx.c`
Driver for the PCM3052 “Onyx” codec used in newer Apple hardware. Important symbols are the `struct onyx` state/cache, register read/write helpers, ALSA control callbacks (volume, mute, capture source, S/PDIF status/control, filter toggles), transfer constraints (`onyx_transfers`), clock-switch/PM hooks, and the I2C probe/remove path that registers an `aoa_codec`. Dependencies include I2C SMBus, AOA codec/fabric/soundbus APIs, and GPIO reset/amp control; integration role is a codec plugin that exposes mixers and PCM capabilities through soundbus attachment. Risks/study notes: register cache covers write-only registers, analog/SPDIF locks intentionally block some controls while streams are active, and connected-endpoint bitmasks materially change exported controls and transfer tables.

## `sources/bpf-next/sound/aoa/codecs/onyx.h`
Register/bitfield definitions for the PCM3052 codec. It defines register numbers, mute/filter/SPDIF bits, and the `FIRSTREGISTER` offset used by the cache logic in `onyx.c`; study note: these constants are effectively the hardware ABI for all register programming in the driver.

## `sources/bpf-next/sound/aoa/codecs/tas-basstreble.h`
Static lookup tables for TAS3004 bass/treble programming. It exposes range constants, `tas3004_treble_table`, a bass delta table, and inline accessors; integration role is deterministic DSP coefficient selection without runtime math. Study note: comments mention smoothing/typo corrections relative to the datasheet.

## `sources/bpf-next/sound/aoa/codecs/tas-gain-table.h`
Large generated gain table for TAS volume/mixer coefficients. Purpose is to avoid runtime floating-point/log math; `tas.c` indexes this table for volume and mixer programming. Study note: header preserves the generator formula and embeds the full coefficient table directly into the binary.

## `sources/bpf-next/sound/aoa/codecs/tas.c`
Driver for TAS codec chips on Apple hardware. Key pieces are `struct tas`, register-write and helper setters (`tas_set_volume`, `tas_set_mixer`, `tas3004_set_drc`, bass/treble), a broad set of ALSA controls, transfer capabilities, reset/clock/PM sequencing, and I2C probe/remove registration as an `aoa_codec`. Dependencies are I2C, AOA core, GPIO reset/amp methods, soundbus attach hooks, and the static gain/treble/bass tables; integration role is another codec plugin with richer DSP-style mixer state than Onyx. Risks/study notes: comments admit hardware/modeling gaps (connected endpoints ignored, mono microphone assumptions, right-channel delay issue), and much behavior depends on cached software state replayed on clock/resume events.

## `sources/bpf-next/sound/aoa/codecs/tas.h`
Hardware register/bit definitions for TAS codecs. It defines control register layouts, DRC bounds, and constants used throughout `tas.c`; integration role is purely register-programming support.

## `sources/bpf-next/sound/aoa/codecs/toonie.c`
Very small codec plugin for the Toonie DAC. It exposes fixed playback-only transfer capabilities, minimal PM stubs, and module init/exit that register a single global `struct toonie` as an `aoa_codec`; integration role is the simplest AOA codec path. Risks/study notes: assumes exactly one connected output bit (`connected == 1`) and uses a singleton global instead of per-device probing.

## `sources/bpf-next/sound/aoa/core/Makefile`
Build definition for the AOA core library/module `snd-aoa.o` from `core.o`, `alsa.o`, `gpio-pmf.o`, and `gpio-feature.o`. Integration note: these four files are the non-codec foundation shared by fabrics and codecs.

## `sources/bpf-next/sound/aoa/core/alsa.c`
AOA’s ALSA helper layer. Important symbols are `aoa_alsa_init/cleanup`, the singleton `aoa_card`, `aoa_get_card`, `aoa_snd_device_new`, and `aoa_snd_ctl_add`; dependencies are ALSA core/device APIs and module parameters. Integration role is card creation plus convenience wrappers used by codecs/fabrics. Risks/study notes: hard single-card design (`aoa_card` global) constrains the whole subsystem and explains several comments elsewhere.

## `sources/bpf-next/sound/aoa/core/alsa.h`
Private header for the ALSA helper functions. It just declares `aoa_alsa_init` and `aoa_alsa_cleanup` and includes `aoa.h`; integration role is local plumbing for `core.c`.

## `sources/bpf-next/sound/aoa/core/core.c`
Implements AOA’s codec/fabric registry and single-active-fabric policy. Key symbols are global `fabric`, `codec_list`, `attach_codec_to_fabric`, `aoa_codec_register/unregister`, `aoa_fabric_register/unregister`, and `aoa_fabric_unlink_codec`. Dependencies are module refcounting, list management, and the ALSA helper layer; integration role is the control plane joining discovered codecs to the currently active fabric. Risks/study notes: module ownership/refcounting is central, fabric callbacks can fail partway through codec attachment, and the subsystem intentionally only supports one fabric/card at a time.

## `sources/bpf-next/sound/aoa/core/gpio-feature.c`
Implements GPIO control via direct PowerMac feature calls. Important symbols are the GPIO lookup helpers, `FTR_GPIO`-generated set/get methods, interrupt-backed notify support, detection readers, and exported `ftr_gpio_methods`. Dependencies are Open Firmware nodes/properties, PMAC feature APIs, IRQ mapping/requesting, and delayed work; integration role is one backend for `struct gpio_methods`. Risks/study notes: file-level globals hold machine GPIO numbers/state, active polarity varies per property, and detection notifications rely on dual-edge IRQ setup plus delayed work to run callbacks safely.

## `sources/bpf-next/sound/aoa/core/gpio-pmf.c`
Parallel GPIO backend using PowerMac platform functions (PMF) instead of raw feature registers. Key items are `PMF_GPIO`-generated muting methods, PMF IRQ client registration for notify callbacks, detection queries via `pmf_call_function`, and exported `pmf_gpio_methods`. Integration role matches `gpio-feature.c` but through PMF abstractions; study notes: state is still cached in `implementation_private`, and lifecycle code must unregister IRQ clients and cancel delayed work before freeing.

## `sources/bpf-next/sound/aoa/fabrics/Kconfig`
Defines `SND_AOA_FABRIC_LAYOUT`, the layout-id-based fabric, selecting soundbus and I2S support. Integration role is to enable the machine-description glue layer that binds codecs to Apple hardware layouts.

## `sources/bpf-next/sound/aoa/fabrics/Makefile`
Builds the layout fabric module `snd-aoa-fabric-layout.o` from `layout.o`. Straightforward build glue.

## `sources/bpf-next/sound/aoa/fabrics/layout.c`
Machine/layout glue for AOA. Important content includes the static `layouts[]` table mapping `layout-id`/`device-id` to codec names and connector maps, `layout_dev` runtime state, the `layout_fabric` callbacks, GPIO-driven mixer/autoswitch controls, and the soundbus probe/remove path that initializes GPIO methods, registers the fabric, and requests codec modules. Dependencies span Open Firmware properties, AOA core, soundbus, GPIO backends, and ALSA control APIs; integration role is the subsystem-specific orchestrator that turns machine metadata into working codec/soundbus bindings. Risks/study notes: much behavior is table-driven and hardware-assumption-heavy, only one `layout_device` is supported, and several comments explicitly call out incompleteness or guessed mappings.

## `sources/bpf-next/sound/aoa/soundbus/Kconfig`
Defines `SND_AOA_SOUNDBUS` and `SND_AOA_SOUNDBUS_I2S`. Purpose is to gate the generic Apple soundbus layer and its I2S implementation; integration note: I2S support depends on PCI and the generic soundbus option.

## `sources/bpf-next/sound/aoa/soundbus/Makefile`
Builds `snd-aoa-soundbus.o` from `core.o` and `sysfs.o`, and conditionally descends into `i2sbus/`. Integration role is the build entry for the transport layer beneath fabrics/codecs.

## `sources/bpf-next/sound/aoa/soundbus/core.c`
Implements the generic AOA soundbus device model. Important symbols are ref helpers (`soundbus_dev_get/put`), bus callbacks (`soundbus_probe`, `soundbus_device_remove`, `soundbus_device_shutdown`, `soundbus_uevent`), device registration (`soundbus_add_one/remove_one`), driver registration, and the `soundbus_bus_type`. Dependencies are the device model, OF platform devices/properties, and `sysfs.c`-defined attribute groups. Integration role is to provide a bus that fabric drivers bind to and that transport implementations expose devices on. Risks/study notes: uevent formatting manually walks OF `compatible` strings, add/remove sanity checks assume uninitialized PCM naming, and probe/remove refcounting is explicit.

## `sources/bpf-next/sound/aoa/soundbus/i2sbus/Makefile`
Builds the I2S soundbus module `snd-aoa-i2sbus.o` from `core.o`, `pcm.o`, and `control.o`. Integration note: this subset only shows the control-plane file, not PCM/core implementation.

## `sources/bpf-next/sound/aoa/soundbus/i2sbus/control.c`
Implements low-level enable/disable control for Apple I2S buses. Key symbols are `i2sbus_control_init/destroy`, device add/remove bookkeeping, and operations that enable the bus, cell, and clock either via PMF functions or direct KeyLargo feature-control bits based on bus number. Dependencies are macio/PMAC/KeyLargo headers, PMF helpers, and `i2sbus.h`; integration role is the hardware control backend used by the I2S transport layer. Risks/study notes: fallback to raw FCR bits only covers bus 0/1, PMF function discovery is mandatory for other bus numbers, and comments note missing locking/feature-call abstraction around direct register manipulation.
