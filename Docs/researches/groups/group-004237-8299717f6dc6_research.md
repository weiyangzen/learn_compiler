## `sources/bpf-next/sound/pci/asihpi/hpifunc.c`
- Purpose: high-level HPI client wrapper layer; converts user-facing helper calls into `struct hpi_message` / `struct hpi_response` transactions via `hpi_send_recv()`, and packs adapter/object indexes into 32-bit handles.
- Important symbols: `struct hpi_handle` bitfield layout, `hpi_indexes_to_handle()`, `hpi_handle_indexes()`, `hpi_format_create()`, `hpi_stream_estimate_buffer_size()`, and a large family of `hpi_*` wrappers for subsystem, adapter, stream, mixer, and control objects.
- Dependencies/integration: depends on `hpi_internal.h` message/response layouts, constants like `HPI_OBJ_*` / `HPI_*`, and `hpimsginit.h` for request initialization; this is the main API surface consumed by ALSA/kernel callers and by ioctl paths through `hpi_send_recv()`.
- Risks: many wrappers write output pointers unconditionally; handle packing relies on compiler bitfield layout matching the protocol; several copy/paste-looking issues are visible, especially `hpi_instream_group_get_map()` using `HPI_ISTREAM_HOSTBUFFER_FREE`, `hpi_tuner_query_gain()` querying `HPI_TUNER_BAND`, and `hpi_mixer_get_control_by_index()` storing `hr.u.m.control_index` into `pw_control_type`.
- Study notes: most functions are thin and repetitive, so focus on the helper primitives (`hpi_control_param_*`, handle conversion, format conversion) and then spot-check object-specific wrappers for message function IDs and field packing.

## `sources/bpf-next/sound/pci/asihpi/hpimsginit.c`
- Purpose: canonical message/response initialization helpers for HPI protocol v0 and v1.
- Important symbols: `msg_size[]` / `res_size[]` tables from `HPI_MESSAGE_SIZE_BY_OBJECT` and `HPI_RESPONSE_SIZE_BY_OBJECT`; `hpi_init_message()`, `hpi_init_response()`, `hpi_init_message_response()`, plus v1 variants; `gwSSX2_bypass` flips request type to `HPI_TYPE_SSX2BYPASS_MESSAGE`.
- Dependencies/integration: uses `array_index_nospec()` to sanitize object indexes before table lookup; every caller in `hpifunc.c`, `hpimsgx.c`, and `hpioctl.c` relies on these helpers to zero the right amount of a union-style message/response buffer and set default error state.
- Risks: size correctness depends entirely on the per-object size tables; visible code never updates `gwSSX2_bypass`, so alternate request typing is latent state; `hpi_init_response()` only clears `sizeof(*phr)`, assuming that is always at least the effective response size.
- Study notes: this file is the protocol framing root; understanding its versioning and sizing behavior makes the rest of the HPI stack easier to read.

## `sources/bpf-next/sound/pci/asihpi/hpimsginit.h`
- Purpose: declarations for HPI message/response initialization helpers.
- Important symbols: prototypes for `hpi_init_response()`, `hpi_init_message_response()`, `hpi_init_responseV1()`, and `hpi_init_message_responseV1()`.
- Dependencies/integration: included anywhere code constructs HPI messages; separates generic init helpers from transport and object-specific wrappers.
- Risks: header exposes v1/v0 split but no explanatory types, so misuse depends on callers understanding protocol version and buffer sizing.
- Study notes: minimal API header; pair it with `hpimsginit.c` and `hpi_internal.h` when tracing message lifecycle.

## `sources/bpf-next/sound/pci/asihpi/hpimsgx.c`
- Purpose: “extended message” layer that adds adapter creation dispatch, cached open responses, per-owner stream open tracking, and subsystem-level lifecycle handling above hardware-specific entry points.
- Important symbols: `asihpi_pci_tbl[]` from `hpipcida.h`, `hpi_entry_points[]`, `msgx_lock`, cached response arrays like `rESP_HPI_ADAPTER_OPEN`, per-stream ownership tables `outstream_user_open` / `instream_user_open`, and dispatcher `hpi_send_recv_ex()`.
- Dependencies/integration: bridges generic HPI messages to hardware handlers selected from PCI IDs; relies on `hpi_init_message_response()`, debug helpers, `HPI_COMMON()`, and ownership handle passed from ioctl/file context.
- Risks: heavy global mutable state; ownership is tracked only for streams, not mixers/adapters; logging permanently disables after `HPI_ERROR_DSP_COMMUNICATION` or worse; cached open responses can go stale if hardware state changes outside expected paths.
- Study notes: the key control flow is `hpi_send_recv_ex()` → object-specific dispatcher → either cached handler or `hw_entry_point()`; `adapter_prepare()` pre-opens objects and seeds the caches.

## `sources/bpf-next/sound/pci/asihpi/hpimsgx.h`
- Purpose: public interface for the extended HPI message layer.
- Important symbols: `HPIMSGX_ALLADAPTERS`, `hpi_send_recv_ex()`, and `#define HPI_MESSAGE_LOWER_LAYER hpi_send_recv_ex`.
- Dependencies/integration: lets upper layers treat `hpi_send_recv_ex()` as the lower transport/dispatch primitive while preserving owner context.
- Risks: the macro alias hides the fact that this layer is stateful and not a pure transport.
- Study notes: small but important glue header; ownership-aware dispatch originates here.

## `sources/bpf-next/sound/pci/asihpi/hpioctl.c`
- Purpose: Linux ioctl bridge for HPI user space, plus PCI probe/remove and module init/exit for AudioScience adapters.
- Important symbols: module params `prealloc_stream_buf` and `hpi_debug_level`; global `adapters[HPI_MAX_ADAPTERS]`; `asihpi_hpi_ioctl()`, `asihpi_adapter_probe()`, `asihpi_adapter_remove()`, `asihpi_init()`, `asihpi_exit()`, and exported `hpi_send_recv()`.
- Dependencies/integration: uses `hpi_send_recv_ex()` for actual dispatch, `hpi_find_adapter()` from lower layers, Linux PCI APIs for BAR mapping and IRQ setup, and per-adapter mutex/buffer state from `struct hpi_adapter`.
- Risks: ioctl only special-cases embedded stream data pointers for `HPI_OSTREAM_WRITE` / `HPI_ISTREAM_READ`; other pointer-bearing messages depend on protocol discipline; probe error paths do not visibly send adapter-delete if create succeeded later fails; local `adapter` is copied into global state before mutex re-init, which is deliberate but subtle.
- Study notes: split the file mentally into two parts: user-space marshalling in `asihpi_hpi_ioctl()`, and hardware discovery/lifecycle in probe/remove.

## `sources/bpf-next/sound/pci/asihpi/hpioctl.h`
- Purpose: declarations for ioctl-facing HPI driver entry points and the kernel-owner sentinel.
- Important symbols: `asihpi_adapter_probe/remove`, `asihpi_init/exit`, `asihpi_hpi_release`, `asihpi_hpi_ioctl`, `hpi_send_recv`, and `HOWNER_KERNEL`.
- Dependencies/integration: shared by HPI wrappers that need a kernel-context send/receive path and by module registration code.
- Risks: `HOWNER_KERNEL` is a raw sentinel pointer value, so ownership comparisons are convention-based.
- Study notes: use this as the boundary between generic HPI wrappers and Linux file/device plumbing.

## `sources/bpf-next/sound/pci/asihpi/hpios.c`
- Purpose: Linux OS adaptation helpers for delay and coherent DMA allocation.
- Important symbols: `hpios_delay_micro_seconds()`, `hpios_locked_mem_alloc()`, `hpios_locked_mem_free()`.
- Dependencies/integration: wraps kernel timing primitives (`schedule_timeout_uninterruptible`, `udelay`, `mdelay`) and DMA APIs (`dma_alloc_coherent`, `dma_free_coherent`) behind HPI naming.
- Risks: delay behavior changes sharply by duration and interrupt context; DMA address logging truncates `dma_handle` to `unsigned int`.
- Study notes: small support file; mostly relevant when studying DMA-backed stream or firmware paths elsewhere in the HPI stack.

## `sources/bpf-next/sound/pci/asihpi/hpios.h`
- Purpose: Linux-specific HPI platform header defining OS macros, DMA handle types, ioctl ABI, locking wrappers, and per-adapter driver state.
- Important symbols: `struct consistent_dma_area`, `struct hpi_ioctl_linux`, `HPI_IOCTL_LINUX`, `struct hpios_spinlock`, `cond_lock()` / `cond_unlock()`, and `struct hpi_adapter`.
- Dependencies/integration: centralizes kernel includes and shapes how HPI code deals with lock context, ioctl ABI, DMA memory, and PCI driver private data.
- Risks: `hpios_spinlock.lock_context` is mutable shared state on the lock object itself, so correctness relies on strict lock/unlock pairing; `hpios_locked_mem_get_phys_addr()` narrows `dma_addr_t` into `u32`.
- Study notes: this file explains many conventions that otherwise look odd in `hpimsgx.c` and `hpioctl.c`, especially mixed atomic/non-atomic locking.

## `sources/bpf-next/sound/pci/asihpi/hpipcida.h`
- Purpose: raw initializer fragment for the AudioScience PCI ID table.
- Important symbols: two entries mapping TI/Audioscience PCI IDs to handler entry points `HPI_6205` and `HPI_6000`, terminated by `{0}`.
- Dependencies/integration: textually included into `asihpi_pci_tbl[]` in `hpimsgx.c`; `driver_data` is used as a casted function pointer.
- Risks: function-pointer-through-`kernel_ulong_t` packing is ABI-sensitive and assumes the surrounding `struct pci_device_id` layout/usage.
- Study notes: grouping comment matters because lookup dispatch is entirely driven by these initializer rows.

## `sources/bpf-next/sound/pci/atiixp.c`
- Purpose: ALSA PCI driver for ATI IXP AC97 audio controllers, covering AC97 codec access, DMA engine management, PCM setup, SPDIF, interrupts, suspend/resume, and proc debug.
- Important symbols: extensive `ATI_REG_*` register map; DMA descriptors `struct atiixp_dma_desc`; device state `struct atiixp`; DMA ops tables; PCM ops (`snd_atiixp_*_ops`); probe path `__snd_atiixp_probe()`.
- Dependencies/integration: built on ALSA core/PCM/AC97 helpers, PCI managed resources, and interrupt handling; `spdif_aclink`, `ac97_clock`, `ac97_quirk`, and `ac97_codec` are module-level configuration knobs.
- Risks: codec detection and suspend/resume iterate fixed codec slots, while `chip->ac97[i]` may be NULL for missing codecs; DMA pointers are cast to `u32`, matching old hardware assumptions; `snd_atiixp_pcm_pointer()` busy-polls up to 1000 reads on invalid positions.
- Study notes: the driver structure is conventional ALSA: register definitions, low-level codec/DMA helpers, PCM callbacks, mixer setup, power management, then PCI probe.

## `sources/bpf-next/sound/pci/atiixp_modem.c`
- Purpose: ALSA PCI driver for ATI IXP MC97 modem controllers; structurally mirrors `atiixp.c` but with modem-specific register map and simpler PCM feature set.
- Important symbols: modem-flavored `ATI_REG_*` definitions, `struct atiixp_modem`, playback/capture DMA ops, `snd_atiixp_codec_write()` special-case for `AC97_GPIO_STATUS`, and probe path `__snd_atiixp_probe()`.
- Dependencies/integration: uses ALSA core/PCM/AC97 like the audio driver, but exposes a modem-class PCM device and programs line-rate registers directly in `snd_atiixp_pcm_hw_params()`.
- Risks: same NULL-codec concern in suspend/resume loops; rate support is constrained through a manual list rather than broad capability discovery; a number of structures/flow paths are cloned from `atiixp.c`, so fixes likely need to be mirrored.
- Study notes: easiest way to read this file is as a modem-specialized fork of the audio driver; compare matching functions across the two files.

## `sources/bpf-next/sound/pci/au88x0/Makefile`
- Purpose: Kbuild definitions for three separate Aureal Vortex driver variants.
- Important symbols: composite objects `snd-au8810-y`, `snd-au8820-y`, `snd-au8830-y`; `obj-$(CONFIG_SND_AU8810)` etc.
- Dependencies/integration: each variant is compiled from a single top-level `.c` that textually includes shared implementation units plus a chip-specific header.
- Risks: the build model depends on C inclusion and chip-specific macro definitions rather than conventional separate compilation, so refactors must preserve include ordering.
- Study notes: this Makefile explains why the shared headers declare many `static` functions and why variant source files are thin wrappers.

## `sources/bpf-next/sound/pci/au88x0/au8810.c`
- Purpose: AU8810 variant wrapper selecting PCI IDs and pulling in the shared Aureal Vortex implementation set.
- Important symbols: `snd_vortex_ids[]` with `PCI_DEVICE_ID_AUREAL_ADVANTAGE`; includes `au88x0_core.c`, `au88x0_pcm.c`, `au88x0_mixer.c`, `au88x0_mpu401.c`, `au88x0_game.c`, `au88x0_eq.c`, `au88x0_a3d.c`, `au88x0_xtalk.c`, and `au88x0.c`.
- Dependencies/integration: relies on `CHIP_AU8810` from `au8810.h` to specialize shared code at compile time.
- Risks: behavior is shaped almost entirely by included C files and macros, so local reasoning requires reading the shared implementation with the right chip macro context.
- Study notes: treat this as a build-time composition file, not an implementation file.

## `sources/bpf-next/sound/pci/au88x0/au8810.h`
- Purpose: AU8810-specific hardware definition header containing register addresses, resource counts, routing offsets, and bitfield macros.
- Important symbols: `CARD_NAME`, `NR_*` resource counts, ADB/WTDMA register addresses, mixer/SRC/FIFO/CODEC/SPDIF/IRQ register definitions, and address-translation macros like `ADB_SRCOUT(x)` / `ADB_CODECOUT(x)`.
- Dependencies/integration: consumed by shared Aureal code through `au88x0.h`; chip geometry and register layout are compile-time selected through these constants.
- Risks: very dense magic-number map with minimal type safety; route helper semantics are encoded in macros, so off-by-one/channel mistakes are easy to make.
- Study notes: this header is the AU8810 hardware spec slice; cross-compare with `au8820.h` and `au8830.h` to see which subsystems differ per chip.

## `sources/bpf-next/sound/pci/au88x0/au8820.c`
- Purpose: AU8820 variant wrapper for the original Vortex chip.
- Important symbols: `snd_vortex_ids[]` with `PCI_DEVICE_ID_AUREAL_VORTEX_1`; includes `au88x0_synth.c` in addition to core/pcm/mpu401/game/mixer/shared driver code.
- Dependencies/integration: specialized by `CHIP_AU8820`; excludes some non-AU8820 features through conditional logic in shared headers/source.
- Risks: same include-order and macro-coupling issues as the other variant wrappers.
- Study notes: the include set differs from AU8810/AU8830, which hints that wavetable synth support is compiled for this chip.

## `sources/bpf-next/sound/pci/au88x0/au8820.h`
- Purpose: AU8820 hardware map and compile-time chip capabilities.
- Important symbols: `NR_ADB/NR_WT/NR_SRC/...`, register base addresses for DMA/ADB/MIXER/SRC/FIFO/CODEC/SPDIF/IRQ, and route translation macros such as `ADB_DMA(x)` and `ADB_WTOUT(x,y)`.
- Dependencies/integration: drives the shared Vortex implementation when `CHIP_AU8820` is defined; especially important for the no-A3D/no-EQ feature shape visible in shared code conditionals.
- Risks: comments note guesses and incomplete confirmation for some values; many offsets overload the same channel space with context-dependent meaning.
- Study notes: compare `NR_*` and offset macros with the other chip headers to understand how one shared codebase spans materially different hardware layouts.

## `sources/bpf-next/sound/pci/au88x0/au8830.c`
- Purpose: AU8830 variant wrapper for Vortex 2.
- Important symbols: `snd_vortex_ids[]` with `PCI_DEVICE_ID_AUREAL_VORTEX_2`; includes synth, EQ, A3D, xtalk, and shared driver code.
- Dependencies/integration: `CHIP_AU8830` enables the richest shared feature set and revision checks in `au88x0.c`.
- Risks: same C-inclusion composition model; most behavior is hidden in shared files not shown here.
- Study notes: read together with `au8830.h` and `au88x0.c` for the variant-specific policy differences.

## `sources/bpf-next/sound/pci/au88x0/au8830.h`
- Purpose: AU8830/Vortex 2 hardware definition header with the largest resource map.
- Important symbols: expanded `NR_*` counts, dual-bank WT routing (`OFFSET_WT0` / `OFFSET_WT1`, `ADB_WTOUT(x,y)`), A3D/xtalk/EQ/SPDIF/AC98 offsets, FIFO geometry, and control bits like `CTRL_RST`, `CTRL_SPORT`, `STAT_IRQ`.
- Dependencies/integration: shapes shared code for Vortex 2’s wider feature set, especially wavetable, A3D, SPDIF, and crosstalk paths.
- Risks: header contains unknown/placeholder comments and many packed hardware semantics; correctness depends on shared code interpreting these offsets exactly as intended.
- Study notes: this is the most feature-rich chip header and likely the best reference when studying what the shared Vortex engine supports.

## `sources/bpf-next/sound/pci/au88x0/au88x0.c`
- Purpose: shared ALSA PCI driver glue for the Aureal Vortex family: module params, PCI probe, workarounds, card creation, component registration, and driver registration.
- Important symbols: module params `index[]`, `id[]`, `enable[]`, `pcifix[]`; workaround helpers `vortex_fix_latency()`, `vortex_fix_agp_bridge()`, `snd_vortex_workaround()`; `snd_vortex_create()`, `__snd_vortex_probe()`, and `vortex_driver`.
- Dependencies/integration: depends on chip-specific headers/macros for PCI ID table and counts, and on many shared static functions declared in `au88x0.h` and implemented in included C files.
- Risks: static `dev` probe index assumes linear probe ordering; AU8830 path rejects unknown revisions outright; `sprintf()` is used for card name fields where bounded copies are otherwise preferred.
- Study notes: this is the family-level lifecycle code; feature construction branches mostly on compile-time chip macros rather than runtime detection.

## `sources/bpf-next/sound/pci/au88x0/au88x0.h`
- Purpose: central shared header for the Aureal Vortex family, defining common macros, stream/device structures, and prototypes for the included implementation units.
- Important symbols: `vortex_t`, `stream_t`, PCM type constants (`VORTEX_PCM_*`), IRQ/resource constants, codec bitfield macros, and prototypes for core/DMA/routing/mixer/MIDI/gameport/A3D/EQ functions.
- Dependencies/integration: included by each chip wrapper after the chip-specific header; conditional includes of `au88x0_eq.h`, `au88x0_a3d.h`, and `au88x0_wt.h` are controlled by `CHIP_AU8820` / `CHIP_AU8810`.
- Risks: many `static` prototypes in a header are unusual but required by the include-C build model; structure layout is tightly coupled to shared implementation files not visible here.
- Study notes: this header is the conceptual map of the Vortex driver: ALSA objects, DMA streams, resource routing, and subsystem entry points all show up here.
