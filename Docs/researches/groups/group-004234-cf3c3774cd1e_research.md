## `sources/bpf-next/sound/pci/ac97/ac97_patch.c`
Purpose: vendor- and codec-specific AC'97 patch layer. It augments generic AC'97 mixer/build logic with per-chip controls, default register programming, SPDIF quirks, multichannel jack routing, suspend/resume hooks, and capability flag fixes.

Important symbols/configuration: `patch_build_controls()` is the common control-installer; `reset_tlv()` rewires TLV metadata on existing mixer controls; `ac97_update_bits_page()` is the page-safe vendor-register helper guarded by `page_mutex`. The shared jack/mode helpers (`ac97_surround_jack_mode_*`, `ac97_channel_mode_*`, `is_shared_*`) underpin many codec `update_jacks` callbacks. Each codec family wires behavior through `struct snd_ac97_build_ops` fields such as `build_specific`, `build_spdif`, `build_post_spdif`, `build_3d`, `update_jacks`, `suspend`, and `resume`.

Dependencies: relies on `ac97_local.h`, macros/prototypes from `ac97_patch.h`, ALSA control APIs (`snd_ctl_add`, `snd_ctl_find_id_mixer`, `snd_ctl_make_virtual_master`, follower controls), AC'97 register accessors (`snd_ac97_read`, `snd_ac97_update_bits`, `snd_ac97_write_cache`), and many capability/ID constants from core AC'97 headers.

Integration role: this file is the policy engine for codec initialization. Probe-time code elsewhere selects a `patch_*()` function based on codec ID; that function mutates `ac97->flags`, `caps`, `ext_id`, `rates`, and `build_ops`, then later generic mixer/SPDIF code invokes those build hooks to expose the right controls and program hardware defaults.

Risks: a lot of behavior is encoded as magic register values and subsystem-ID allow/deny lists; mistakes here become board-specific audio routing regressions. Several paths depend on cached register values (`ac97->regs[...]`) matching hardware state. Page-switched vendor registers require careful locking/restoration. There is also a visible likely bug in `patch_ad1986_specific()`: it builds `snd_ac97_ad1986_controls` but passes `ARRAY_SIZE(snd_ac97_ad1985_controls)`, which only stays safe if both arrays remain the same length.

Study notes: the file is organized by vendor family rather than by feature. Good anchor points are `patch_yamaha_*`, `patch_wolfson_*`, `patch_sigmatel_*`, `patch_ad18xx/ad198x`, `patch_alc65x/850`, `patch_cm97xx`, and VIA/ITE/Si3036 tails. For multichannel behavior, trace `channel_mode`/`indep_surround` into each family’s `update_jacks()` implementation.

## `sources/bpf-next/sound/pci/ac97/ac97_patch.h`
Purpose: local macro/prototype header supporting AC'97 patch code. It standardizes mixer-control descriptors and enum metadata used heavily by `ac97_patch.c`.

Important symbols/configuration: `AC97_SINGLE_VALUE` and `AC97_PAGE_SINGLE_VALUE` pack register/shift/mask/invert/page information into `private_value`. `AC97_SINGLE`, `AC97_PAGE_SINGLE`, and `AC97_DOUBLE` generate `snd_kcontrol_new` initializers for common mixer patterns. `struct ac97_enum` plus `AC97_ENUM_*` support enum controls backed by `snd_ac97_*enum_double` helpers.

Dependencies: assumes ALSA control types/macros and internal AC'97 helper functions declared here but implemented in `ac97_codec.c` and related code. The declarations are `static`, so this header is meant for inclusion only inside the AC'97 implementation unit set, not as public API.

Integration role: removes boilerplate from per-codec patch tables and encodes the implicit ABI between control descriptions and generic AC'97 `get/put/info` callbacks.

Risks: the bit-packing scheme in `private_value` is non-obvious and easy to misuse; page-aware controls rely on consumers decoding bit 25+ correctly. Because this is an internal header with `static` prototypes, moving code across translation units would break expectations.

Study notes: read this first before reading control tables in `ac97_patch.c`; most of that file is declarative once these macros are understood.

## `sources/bpf-next/sound/pci/ac97/ac97_pcm.c`
Purpose: AC'97 PCM slot/rate management layer. It maps ALSA playback/capture streams onto AC-link slots, computes valid rates from codec capabilities, programs sample-rate registers, and arbitrates slot ownership across codecs on an AC'97 bus.

Important symbols/configuration: `rate_reg_tables` and `rate_cregs` are the core slot-to-rate-register maps for playback/capture and normal/double-rate modes. `snd_ac97_set_rate()` handles VRA/VRM/DRA/SPDIF cases and updates both hardware registers and `ac97->spdif_status`. `snd_ac97_pcm_assign()` builds runtime `bus->pcms` assignments with per-codec slot maps and rates. `snd_ac97_pcm_open()` locks slots and programs rates; `snd_ac97_pcm_close()` releases them. `snd_ac97_pcm_double_rate_rules()` enforces the “>48kHz implies 2 channels only” ALSA constraint.

Dependencies: uses AC'97 capability helpers/macros from `ac97_local.h`/`ac97_id.h`, ALSA PCM core, codec/bus locking (`reg_mutex`, `bus_lock`), SPDIF status definitions from `asoundef.h`, and exported symbol infrastructure.

Integration role: this is the bridge between generic ALSA PCM objects and codec register programming. Low-level PCI drivers can describe desired AC-link slot usage and delegate the allocation/rate logic here instead of hardcoding per-controller routing.

Risks: slot assignment is stateful and shared across codecs; bad locking or stale `used_slots` state would create cross-stream conflicts. Rate programming mixes cached and live register semantics. Double-rate support is intentionally narrow: only front DAC, codec 0, specific slot layouts. Some hardware exceptions are embedded in SPDIF handling (`CS_SPDIF`, `CM9739`).

Study notes: follow the lifecycle `snd_ac97_pcm_assign()` -> `snd_ac97_pcm_open()` -> `snd_ac97_set_rate()` -> `snd_ac97_pcm_close()`. The `get_pslots()` logic explains how multicodec and AMAP/rev2.2 buses expose different slot layouts.

## `sources/bpf-next/sound/pci/ac97/ac97_proc.c`
Purpose: `/proc` introspection for AC'97 buses/codecs. It prints decoded capability, routing, SPDIF, modem, and raw-register state, with optional debug write access.

Important symbols/configuration: `snd_ac97_proc_read_main()` is the main formatted dump; `snd_ac97_proc_read_functions()` decodes function-select/sense info for rev 2.3+ codecs; `snd_ac97_proc_regs_read[_main]()` prints raw register values. `snd_ac97_proc_init()` and `snd_ac97_bus_proc_init()` create per-codec and per-bus proc entries; `CONFIG_SND_DEBUG` enables `snd_ac97_proc_regs_write()` for direct register poking.

Dependencies: ALSA proc/info API, AC'97 register helpers, `ac97_local.h`, and many capability constants from `sound/ac97_codec.h` / `ac97_id.h`. Uses `page_mutex` because many dumps temporarily switch AC'97 pages or AD18xx codec selection.

Integration role: debugging and field-diagnostics surface. It is especially important for board-quirk work because the patch layer above makes many hidden routing/capability changes that this proc output reveals.

Risks: proc reads are not purely passive; they write function/page/select registers during probing and restore them afterward, so correctness depends on that restoration path. Raw proc writes under `CONFIG_SND_DEBUG` can desynchronize software expectations from real board configuration if used carelessly.

Study notes: AD18xx multi-codec handling is special-cased in both normal and raw-reg views. The SPDIF report path also knows about nonstandard Cirrus and Yamaha register layouts, mirroring quirks from `ac97_patch.c`.

## `sources/bpf-next/sound/pci/ad1889.c`
Purpose: ALSA PCI driver for the Analog Devices AD1889 controller. It handles PCI setup, AC'97 link bring-up, PCM playback/capture DMA, interrupts, and a small driver-specific proc dump.

Important symbols/configuration: `struct snd_ad1889` stores PCI/MMIO/AC97/PCM state and two DMA channel state blocks. Inline `ad1889_read*`/`write*` wrap MMIO. `ad1889_channel_reset()` is the common DMA stop/reset path. `snd_ad1889_ac97_*` expose the controller’s embedded AC'97 register window to the generic AC'97 layer. PCM flow is standard ALSA: `*_open`, `*_prepare`, `*_trigger`, `*_pointer`, plus `snd_ad1889_pcm_init()`. Probe path is `snd_ad1889_create()` -> `snd_ad1889_ac97_init()` -> `snd_ad1889_pcm_init()` -> `snd_card_register()`.

Dependencies: PCI core, DMA API, MMIO helpers, ALSA card/PCM/AC97 subsystems, hardware register definitions from `ad1889.h`, and AC'97 quirk tuning support (`snd_ac97_tune_hardware` plus local `ac97_quirks`).

Integration role: concrete low-level transport driver beneath the generic AC'97 mixer/rate machinery. It exposes an AC'97 bus using controller-specific MMIO register accessors, then mostly delegates codec policy to the shared AC'97 code.

Risks: capture path intentionally stays fixed at 48 kHz despite comments that VSR may exist, so capability is conservative. Playback prepare writes controller sample rate register directly (`AD_DS_WAS`) while generic AC'97 init/tuning is also present; if controller and codec expectations diverge, debugging could be subtle. Interrupt logic ignores synth/resampler channels entirely. Free path assumes it is safe to mute/reset while holding the spinlock.

Study notes: this driver is relatively self-contained and a good example of how ALSA PCI drivers bolt generic AC'97 support onto custom DMA engines. The TODO block is still accurate architecturally: no MIDI/gameport/SG DMA/PM, and mixer behavior is mostly inherited from generic AC'97 code.

## `sources/bpf-next/sound/pci/ad1889.h`
Purpose: register map and hardware constants for the AD1889 PCI controller.

Important symbols/configuration: defines MMIO offsets for mixer/channel control (`AD_DS_*`), DMA addresses/counts/control (`AD_DMA_*`), GPIO, AC'97 bridge registers, interrupt bits, power/sample-rate control, and DMA sizing limits (`BUFFER_BYTES_MAX`, `PERIOD_BYTES_*`, `PERIODS_*`). Channel masks like `AD_CHAN_WAV`/`AD_CHAN_ADC` feed reset logic in the driver.

Dependencies: consumed directly by `ad1889.c`; no standalone logic here.

Integration role: it is the controller ABI for the driver. The numeric bit definitions determine how PCM prep/trigger/pointer and AC'97 bring-up manipulate hardware.

Risks: several comments indicate ambiguity or undocumented behavior (`docs say`, reserved bits, etc.), so these constants encode best-known semantics rather than strongly validated hardware contracts. `AD_DMA_IM_DIS` is a complement mask, so callers must use it carefully in read-modify-write sequences.

Study notes: read alongside `ad1889_channel_reset()`, `*_prepare()`, and interrupt code to see which bits matter operationally; many defined blocks are unused because synth/resampler/MIDI features are not implemented.

## `sources/bpf-next/sound/pci/ak4531_codec.c`
Purpose: generic mixer/proc/power-management support for the Asahi Kasei AK4531 codec.

Important symbols/configuration: local control-constructor macros (`AK4531_SINGLE`, `DOUBLE`, `INPUT_SW`, plus TLV variants) encode register/shift/mask metadata into `private_value`. The corresponding `snd_ak4531_*` info/get/put handlers perform mutex-guarded cached-register access and hardware writes through `ak4531->write`. `snd_ak4531_controls[]` is the complete mixer definition set. `snd_ak4531_initial_map` provides reset defaults. `snd_ak4531_mixer()` allocates/initializes the codec object, registers controls, sets the mixer name, and creates proc/device entries.

Dependencies: ALSA core/control/TLV APIs, `sound/ak4531_codec.h` for register IDs and struct layout, and a caller-provided low-level write callback. PM hooks (`snd_ak4531_suspend/resume`) are compiled under `CONFIG_PM`.

Integration role: equivalent to the AC'97 shared codec layer, but for AK4531. Board-specific drivers can supply a transport/write function and reuse this generic mixer implementation.

Risks: state is cached in `ak4531->regs`; correctness depends on all writes flowing through this layer. Control packing uses overlapping bitfields (`invert << 22` inside the same word as mask/shift), so maintainers need to preserve the exact encoding scheme. The initialization sequence hardcodes reset/clock assumptions.

Study notes: this file is mostly declarative after understanding the three control families: single scalar, stereo scalar, and 4-way capture-route switches. The proc view is intentionally minimal compared with AC'97.

## `sources/bpf-next/sound/pci/ali5451/Makefile`
Purpose: Kbuild fragment for the `snd-ali5451` ALSA PCI driver.

Important symbols/configuration: `snd-ali5451-y := ali5451.o` declares the built object list, and `obj-$(CONFIG_SND_ALI5451) += snd-ali5451.o` ties it to the `CONFIG_SND_ALI5451` config symbol.

Dependencies: standard kernel Kbuild semantics; depends on a sibling `ali5451.o` source object not shown here.

Integration role: build-system entry point that decides whether the ali5451 driver is compiled and linked into the sound PCI subtree.

Risks: none in logic terms; the only practical concern is that behavior is entirely config-driven and this file alone does not reveal module composition beyond a single object.

Study notes: minimal but ABI-relevant in build terms because it defines the module/object name exported to the kernel build.
