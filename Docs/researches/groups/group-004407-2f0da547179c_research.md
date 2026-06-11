## `sources/bpf-next/sound/usb/mixer_quirks.c`
- Purpose: central quirk layer for ALSA USB mixer setup. It adds non-standard mixer controls, jack-detect shims, remote-control support, and feature-unit postprocessing for many vendor-specific USB audio devices.
- Important symbols: `snd_create_std_mono_ctl[_offset|_table]` builds synthetic mono UAC controls; `add_single_ctl_with_resume()` is the common helper for ad hoc controls with suspend/resume replay; `snd_usb_mixer_apply_create_quirk()` is the main VID:PID dispatcher; `snd_usb_mixer_resume_quirk()`, `snd_usb_mixer_rc_memory_change()`, `snd_emuusb_set_samplerate()`, and `snd_usb_mixer_fu_apply_quirk()` are the public integration hooks.
- Device families covered in visible code: Creative/Sound Blaster remote and LEDs, EMU0204, Sony DualSense jack detection via `input_handler`, ASUS Xonar, Digidesign Mbox1, Native Instruments Traktor, M-Audio FTU/C400/C600, Electrix Ebox-44, Focusrite Scarlett/Forte/Scarlett2/FCP handoff, Presonus 1810c handoff, Dell/HP dock jack detection via vendor HDA-style commands, RME status/mixer controls, RME Babyface Pro FS routing/gain/CTL registers, RME Digiface USB, Pioneer/AlphaTheta DJM mixers, plus feature-unit TLV/name quirks.
- Dependencies: generic USB mixer core (`usbaudio.h`, `mixer.h`, `helper.h`), ALSA control/HWDEP/info/TLV APIs, Linux USB/input/HID primitives, and several per-device modules (`mixer_scarlett*.h`, `mixer_us16x08.h`, `mixer_s1810c.h`, `fcp.h`).
- Integration role: this file is the bridge between generic ALSA USB parsing and hardware-specific control planes. Most controls here are backed by raw EP0 vendor/class requests and are registered as ALSA kcontrols so userspace mixers can operate them.
- Risks: many paths rely on reverse-engineered constants, packed `private_value` bitfields, and device-local assumptions. Examples visible here include hardcoded Mbox1 fallback rate `48000`, DualSense matching via sysfs path prefixing, RME/DJM control tables encoded entirely by magic request values, and multiple controls caching state only in `kcontrol->private_value`. Regression risk is high when changing names, bit layouts, or resume behavior.
- Study notes: read this file as a dispatch tree plus helper library. The recurring pattern is “define kcontrol callbacks -> encode device state in `private_value` or `usb_mixer_elem_info` -> send vendor/class control message -> register via `snd_usb_mixer_add_control()` or `snd_usb_mixer_add_list()`”.

## `sources/bpf-next/sound/usb/mixer_quirks.h`
- Purpose: public header exposing the quirk entrypoints used by the rest of the USB audio mixer code.
- Important symbols: `snd_usb_mixer_apply_create_quirk()`, `snd_emuusb_set_samplerate()`, `snd_usb_mixer_rc_memory_change()`, `snd_usb_mixer_fu_apply_quirk()`, and `snd_usb_mixer_resume_quirk()`.
- Dependencies: opaque use of `struct usb_mixer_interface`, `struct snd_usb_audio`, `struct usb_mixer_elem_info`, and `struct snd_kcontrol`, so callers must already include the core mixer/ALSA definitions.
- Integration role: small ABI surface between generic mixer creation/resume/feature-unit code and the quirk implementation in `mixer_quirks.c`.
- Risks: minimal by itself; the main sensitivity is that any signature change here propagates into the generic mixer core.
- Study notes: this header cleanly shows the lifecycle hooks the core mixer expects from the quirk layer.

## `sources/bpf-next/sound/usb/mixer_s1810c.c`
- Purpose: Presonus Studio 1810c/1824/1824c quirk driver that bypasses generic mixer discovery, pushes a known routing map into the hardware, and exposes a small set of front-panel/device switches as ALSA controls.
- Important symbols: `struct s1810c_ctl_packet` and `struct s1810c_state_packet` document the reverse-engineered vendor protocol; `snd_s1810c_send_ctl_packet()` sends command packets; `snd_sc1810c_get_status_field()` performs the required SET_STATE then GET_STATE exchange with matching sequence numbers; `snd_s1810c_init_mixer_maps()` programs default routing/levels; `snd_s1810c_switch_get()/set()` implement generic switch kcontrols; `snd_sc1810_init_mixer()` is the exported entrypoint.
- Configuration/protocol constants: selector IDs (`SC1810C_SEL_DEVICE`, `SC1810C_SEL_MIXER`, `SC1810C_SEL_OUTPUT`), control IDs (`SC1810C_CTL_*`), request IDs/tags/lengths (`SC1810C_CMD_REQ`, `SC1810C_SET_STATE_REQ`, etc.), state-field indexes, and raw mixer level constants like `MIXER_LEVEL_0DB` and `MIXER_LEVEL_N3DB`.
- Dependencies: ALSA control core, USB audio v2 headers, helper/core mixer headers, and `mixer_quirks.h` for integration.
- Integration role: called from `snd_usb_mixer_apply_create_quirk()` for Presonus device IDs. It allocates `struct s1810_mixer_state` into `mixer->private_data`, serializes USB/state access with two mutexes, and registers device-specific ALSA controls such as line source, mute, phantom power, mono, and headphone A/B routing.
- Risks: the file explicitly states the protocol understanding is incomplete. `snd_s1810c_init_mixer_maps()` is largely replaying observed Windows-driver traffic, including repeated writes and comment-marked guesses; that makes maintenance fragile. `snd_s1810c_switch_set()` returns `0` on transport failure instead of propagating the negative error, which can hide device write failures from userspace.
- Study notes: the core design is “program a safe fixed routing graph, then expose only a few boolean/enumerated device toggles.” The sequence-numbered state sync is the key behavior to preserve.

## `sources/bpf-next/sound/usb/mixer_s1810c.h`
- Purpose: declaration header for the Presonus mixer quirk module.
- Important symbols: `snd_sc1810_init_mixer(struct usb_mixer_interface *mixer)`.
- Dependencies: relies on external definition of `struct usb_mixer_interface`.
- Integration role: imported by `mixer_quirks.c` so the Presonus path can delegate mixer creation into this module.
- Risks: none beyond normal cross-file signature coupling.
- Study notes: this header exposes exactly one entrypoint, reinforcing that the module owns its internal protocol/details.

## `sources/bpf-next/sound/usb/mixer_scarlett.c`
- Purpose: Focusrite Scarlett/Forte mixer implementation for older devices where generic UAC2 discovery is insufficient. It creates full ALSA-visible routing, gain, mute, clock, sync, and Forte input controls using Focusrite-specific control semantics.
- Important symbols: `struct scarlett_device_info` is the per-model declarative description; `struct scarlett_mixer_elem_enum_info` describes enum domains and dynamic naming offsets; `add_new_ctl()` is the generic allocator/registrar for Scarlett controls; `scarlett_controls_create_generic()` builds common controls from a `scarlett_device_info`; `snd_scarlett_controls_create()` and `snd_forte_controls_create()` are the public entrypoints.
- Configuration/model tables: `forte_info`, `s6i6_info`, `s8i6_info`, `s18i6_info`, `s18i8_info`, and `s18i20_info` define matrix dimensions, routing option spaces, output groups, and which extra controls exist. The code distinguishes normal Scarlett controls from Forte controls by using different USB request paths (`UAC2_CS_CUR` vs `UAC2_CS_MEM`-style handling).
- Dependencies: ALSA control/TLV APIs, USB audio v2, mixer/helper/power infrastructure, and the generic USB mixer accessors `snd_usb_get_cur_mix_value()` / `snd_usb_set_cur_mix_value()`.
- Integration role: `mixer_quirks.c` dispatches selected Focusrite device IDs here. The module then synthesizes ALSA controls for master/output mute and volume, per-output source routing, matrix input routing and gains, capture routing, clock source, sync meter, and Forte-specific source/HPF/48V/phase/pad/gain controls.
- Risks: model support is table-driven but still heavily magic-numbered (`wIndex`, `wValue`, offsets, mux sizes). Several comments mark paths as “untested”. `forte_get_ctl_value()` does not read hardware and instead returns cached/default values, so userspace can observe stale state after reconnect or out-of-band changes. The older Scarlett path also force-initializes sample rate to 48 kHz during control creation.
- Study notes: this file splits cleanly into two layers: generic kcontrol callback implementations and per-model descriptors. The descriptor tables are the main place to inspect when adding a new Scarlett variant.

## `sources/bpf-next/sound/usb/mixer_scarlett.h`
- Purpose: declaration header for the Scarlett/Forte mixer modules.
- Important symbols: `snd_scarlett_controls_create()` and `snd_forte_controls_create()`.
- Dependencies: external `struct usb_mixer_interface`.
- Integration role: lets `mixer_quirks.c` route older Focusrite device IDs into the appropriate implementation.
- Risks: small API surface; changes here directly affect quirk dispatch in the main mixer quirk file.
- Study notes: the separate entrypoints mirror the protocol split visible in `mixer_scarlett.c` between generic Scarlett devices and the Forte-specific control path.
