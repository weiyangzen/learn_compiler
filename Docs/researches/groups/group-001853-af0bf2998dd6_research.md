## `sources/bpf-next/drivers/hid/bpf/progs/Huion__Inspiroy-2-S.bpf.c`
- Purpose: HID-BPF fixup for Huion Inspiroy 2 S that normalizes three HID nodes across firmware mode and vendor/raw mode, rewrites broken report descriptors, and converts vendor/raw events into usable pen/pad reports.
- Important symbols/config: `VID_HUION`, `PID_INSPIROY_2_S`, descriptor/report length constants, `UDEV_PROP_HUION_FIRMWARE_ID`, `EXPECTED_FIRMWARE_ID`, and stateful globals `last_button_state`, `last_tip_state`, `last_sec_barrel_state`, `force_tip_down_count`.
- Dependencies: relies on `hid_bpf.h`, `hid_bpf_helpers.h`, and `hid_report_helpers.h` macros to synthesize HID descriptors (`fixed_rdesc_pad`, `fixed_rdesc_pen`, `fixed_rdesc_vendor`) and disabled vendor-only placeholder descriptors.
- Integration role: `hid_fix_rdesc` selects replacement descriptors by original `hctx->size`; `inspiroy_2_fix_events` remaps firmware pad shortcut reports into synthetic pad reports and rewrites raw vendor reports into either pad or pen payloads; `probe` only binds to expected descriptor sizes.
- Risks: descriptor routing is size-based, so firmware descriptor changes can break matching; button/wheel mapping is hardcoded from observed values; global state assumes serialized event flow and may misbehave if report ordering changes; forced tip preservation around secondary barrel transitions is heuristic.
- Study notes: vendor mode is always fixed even without udev metadata; firmware-mode pad reports are collapsed to one-button-plus-wheel semantics; disabled descriptors suppress duplicate silent nodes when the firmware ID prefix indicates raw mode is active.

## `sources/bpf-next/drivers/hid/bpf/progs/Huion__Kamvas-Pro-19.bpf.c`
- Purpose: fixes Huion Kamvas Pro 19/27 pen descriptor semantics and rewrites pen events so the third stylus button no longer collides with eraser/invert handling.
- Important symbols/config: two PIDs (`0x006B`, `0x006c`), exact device names, `TEST_PREFIX`, descriptor-size gates (`PRE_240524_RDESC_SIZE`, `FW_240524_RDESC_SIZE`), and runtime flags `prev_was_out_of_range` / `in_eraser_mode`.
- Dependencies: only descriptor/event fixup helpers from `hid_bpf` are used; the large `fixed_rdesc` blob patches the pen block and preserves the rest of the multitouch descriptor, with firmware-aware truncation/copy length.
- Integration role: `hid_fix_rdesc_huion_kamvas_pro_19` swaps in the fixed descriptor for both old and newer firmware layouts; `kamvas_pro_19_fix_3rd_button` copies the original Invert bit into a new button slot unless the state machine detects true eraser mode; `probe` verifies descriptor size, unfixed marker byte, and device name.
- Risks: descriptor copy length differs between firmware generations and depends on exact known sizes; eraser detection is inferred from an out-of-range precondition and may fail if firmware event ordering changes; global booleans are shared across events.
- Study notes: the descriptor explicitly changes `Secondary Tip Switch` to `Secondary Barrel Switch`, inserts a `Button`-page usage for stylus button 3, and keeps support for a firmware variant that appends extra collections after byte 328.

## `sources/bpf-next/drivers/hid/bpf/progs/Huion__Kamvas13Gen3.bpf.c`
- Purpose: enables vendor-mode-first support for Kamvas 13 Gen 3, replacing inadequate vendor descriptors with a pen+custom-pad descriptor and translating raw vendor reports for pen, buttons, wheels, and battery-related device suppression.
- Important symbols/config: descriptor sizes (`36/368/108`), vendor report subtype constants (`0x08`, `0x00`, `0x0e`, `0x0f`), `CUSTOM_PAD_REPORT_ID`, `UDEV_PROP_HUION_FIRMWARE_ID`, `EXPECTED_FIRMWARE_ID`, and `last_button_state`.
- Dependencies: heavy use of `hid_report_helpers.h` to build `fixed_rdesc_vendor`; disabled tablet/wheel descriptors rely on `FixedSizeVendorReport`; event logic assumes 14-byte vendor reports.
- Integration role: `hid_fix_rdesc_huion_kamvas13_gen3` disables firmware-mode tablet/wheel nodes when the firmware ID prefix matches vendor mode, but always fixes the vendor descriptor; `hid_fix_event_huion_kamvas13_gen3` inverts Y tilt for pen reports and emits synthetic pad reports with separate top/bottom wheel axes.
- Risks: simultaneous button holds are explicitly known-bad in vendor mode and filtered only heuristically; pen eraser/invert semantics are intentionally incomplete because only a non-eraser pen was observed; descriptor selection again depends on exact descriptor sizes.
- Study notes: the custom pad report encodes buttons 1-7 plus two wheel channels (`Wheel` and `AC Pan`); wheel direction bytes are normalized from `{1,2}` to `{+1,-1}`; vendor button auto-repeat behavior is documented in comments and influences the filtering policy.

## `sources/bpf-next/drivers/hid/bpf/progs/Huion__Kamvas16Gen3.bpf.c`
- Purpose: same overall strategy as the Kamvas 13 Gen 3 driver, but adapted for Kamvas 16 Gen 3 vendor-format reports and its larger X-axis encoding/button set.
- Important symbols/config: descriptor sizes (`36/328/200`), the same vendor report subtype constants, `CUSTOM_PAD_REPORT_ID`, firmware ID prefix `HUION_M22d_`, and `last_button_state`.
- Dependencies: same HID-BPF/report-helper stack as the 13 Gen 3 variant; `fixed_rdesc_vendor` differs by defining a 24-bit X axis and 8 pad buttons instead of 7.
- Integration role: `hid_fix_rdesc_huion_kamvas16_gen3` disables unused firmware-mode nodes when vendor mode is detected and always replaces the vendor descriptor; `hid_fix_event_huion_kamvas16_gen3` both inverts Y tilt and physically reshuffles report bytes so the 24-bit X axis becomes contiguous before the kernel parses it, then emits custom pad reports for button/wheel traffic.
- Risks: byte rearrangement in-place is tightly coupled to the observed raw packet layout; simultaneous-button filtering remains heuristic; comments note the format similarity to the Kamvas 13 Gen 3, so divergence in future firmware may silently invalidate assumptions.
- Study notes: button map expands to 8 bits, with button 7 and 8 representing wheel-center buttons; the descriptor advertises physical dimensions derived from documented resolution/LPI and the raw X/Y maxima embedded in the proprietary format.

## `sources/bpf-next/drivers/hid/bpf/progs/Huion__KeydialK20-Bluetooth.bpf.c`
- Purpose: converts the Bluetooth Keydial K20 from multiple keyboard/consumer/mouse style reports into a single tablet-pad-style synthetic report while disabling the silent puck node.
- Important symbols/config: `BT_PAD_REPORT_DESCRIPTOR_LENGTH`, `BT_PUCK_REPORT_DESCRIPTOR_LENGTH`, input report IDs `1/2/5`, synthetic `OUR_REPORT_ID 11`, and persistent `last_button_state`.
- Dependencies: uses `hid_report_helpers.h` to build a synthetic keypad/tablet-function-keys descriptor with 19 logical buttons plus wheel; no udev vendor-mode switching is involved for Bluetooth.
- Integration role: `k20_bt_fix_rdesc` replaces the active pad descriptor and disables the unused puck descriptor; `k20_bt_fix_events` decodes keyboard shortcut packets into bit positions, tracks the wheel-center Play/Pause button via consumer control report `2`, and maps mouse report `5` wheel deltas into the synthetic report.
- Risks: button decoding depends on a hardcoded usage-to-button table and modifier interpretation; consumer control logic only recognizes `PlayPause` (`0xcd`); wheel delta is copied verbatim from the mouse report without range normalization beyond the descriptor.
- Study notes: the synthetic report reserves buttons 1-10 as standard button usages and 0x31-0x3a for higher-numbered pad buttons; this mirrors the USB Keydial mapping but works entirely within the existing Bluetooth event stream.

## `sources/bpf-next/drivers/hid/bpf/progs/Huion__KeydialK20.bpf.c`
- Purpose: unified USB Keydial K20 fixup for both firmware mode and tablet/raw mode, with descriptor replacement plus event translation into a stable tablet-pad report.
- Important symbols/config: firmware ID prefix `HUION_T21h_`, descriptor sizes `18/135/108`, report IDs for keyboard/puck/vendor traffic, and persistent `last_button_state`.
- Dependencies: descriptor construction uses `hid_report_helpers.h`; mode selection depends on `UDEV_PROP_HUION_FIRMWARE_ID`; the pad descriptor and vendor descriptor intentionally share the same synthetic event layout.
- Integration role: `k20_fix_rdesc` disables pad/puck nodes when udev marks raw mode, otherwise patches firmware-mode pad descriptor and always rewrites the vendor descriptor; `k20_fix_events` handles raw vendor reports directly or firmware-mode keyboard shortcut reports via a hardcoded key/modifier mapping into a 19-button bitfield.
- Risks: firmware-mode wheel/puck events are explicitly considered unreliable and mostly ignored, so full fidelity requires raw mode; descriptor matching is size-based; button mapping logic assumes the observed shortcut profile.
- Study notes: raw mode preserves wheel data from `data[5]`, including converting `2` to `0xff` for negative motion; firmware mode intentionally emits wheel `0` even when the physical dial exists, documenting a functional limitation of this compatibility path.

## `sources/bpf-next/drivers/hid/bpf/progs/IOGEAR__Kaliber-MMOmentum.bpf.c`
- Purpose: simple descriptor-only fix for an IOGEAR MMO mouse whose extra 7 buttons are marked constant and therefore ignored by the kernel.
- Important symbols/config: shared vendor ID `0x258A`, PID `0x0027`, and hardcoded descriptor offsets `{84, 112, 140}`.
- Dependencies: only `hid_bpf`/helper headers; no event rewriting, only `HID_BPF_RDESC_FIXUP`.
- Integration role: `hid_fix_rdesc` verifies the device appears to be the keyboard interface (`data[3] == 0x06`) and flips `Input (Cnst,Var,Abs)` to `Input (Data,Var,Abs)` at the known offsets; `probe` restricts binding to descriptor size `213`.
- Risks: exact byte offsets are firmware-specific; the “keyboard interface” check is shallow and only inspects one descriptor byte; no guard confirms all three target offsets still match expected surrounding structure.
- Study notes: this is one of the smallest fixups in the set and demonstrates the common pattern of patching only individual descriptor bytes instead of replacing the full descriptor.

## `sources/bpf-next/drivers/hid/bpf/progs/Logitech__SpaceNavigator.bpf.c`
- Purpose: corrects SpaceNavigator descriptors that incorrectly mark 6-axis translation/rotation inputs as relative instead of absolute.
- Important symbols/config: Logitech VID/PID, known descriptor sizes `202/217/228`, and patch offsets `{32, 36, 49, 53}` covering multiple firmware variants.
- Dependencies: descriptor-only fix using `hid_bpf` helpers; comments reference a prior kernel attempt with incorrect offsets.
- Integration role: `hid_fix_rdesc` scans all known input-item offsets and converts `0x81 0x06` to `0x81 0x02`; `probe` accepts only known descriptor sizes and rejects already-fixed descriptors by checking both old and newer offset pairs.
- Risks: the code deliberately applies all known offsets regardless of descriptor size, which is tolerant but broad; unknown firmware layouts remain unsupported; there is no deeper structural validation beyond size and current bytes.
- Study notes: this file is notable for explicitly handling multiple hardware generations and for using probe-time “kernel already fixed?” detection to avoid double-patching.

## `sources/bpf-next/drivers/hid/bpf/progs/Makefile`
- Purpose: build system for all `.bpf.c` programs in this directory, including generation of `vmlinux.h`, local libbpf bootstrap artifacts, and `bpftool`.
- Important symbols/config: `OUTPUT`, `TOOLS_PATH`, `BPFTOOL_SRC`, `LIBBPF_SRC`, `VMLINUX_BTF_PATHS`, `INCLUDES`, `CFLAGS`, `SOURCES`, `TARGETS`, and the `VMLINUX_H` override.
- Dependencies: requires `clang`, `llvm-strip`, kernel `tools/` subtrees for `libbpf` and `bpftool`, and some usable BTF source from the probed `VMLINUX_BTF_PATHS`.
- Integration role: `%.bpf.o` compiles each BPF program with `--target=bpf -O2 -Wall -Werror`, `vmlinux.h` is generated from BTF via `bpftool btf dump`, and local bootstrap builds of libbpf/bpftool are used unless overridden.
- Risks: build success depends on finding a matching `vmlinux` BTF; compilation treats warnings as errors; `VMLINUX_BTF` picks the first existing path, which may not match the intended kernel tree if multiple candidates exist.
- Study notes: `FixedSizeVendorReport`-style descriptor synthesis in these sources depends on generated `vmlinux.h` and libbpf headers being available locally; `CROSS_COMPILE` changes how bootstrap `bpftool` is built.

## `sources/bpf-next/drivers/hid/bpf/progs/Microsoft__Xbox-Elite-2.bpf.c`
- Purpose: remaps Bluetooth Xbox Elite 2 paddle bits from the unusable Consumer usage `Assign Selection` into button usages that Linux/SDL can interpret as trigger-happy buttons.
- Important symbols/config: `OFFSET_ASSIGN_SELECTION 211`, `ORIGINAL_RDESC_SIZE 464`, original/fixed descriptor slices `rdesc_assign_selection` and `fixed_rdesc_assign_selection`, plus `_Static_assert`s enforcing replacement size compatibility.
- Dependencies: descriptor-only patch using raw byte blobs; no event rewrite path.
- Integration role: `hid_fix_rdesc` first verifies the expected descriptor subrange exists at the hardcoded offset, then overwrites it with the alternative block that closes the consumer collection and opens a gamepad/button collection; `probe` ensures correct size and pre-patch bytes.
- Risks: tightly bound to one exact descriptor revision and offset; if Microsoft changes any earlier bytes, the replacement will refuse to apply; comments mention desired Linux button numbering but the patch encodes only HID semantics, not userspace behavior directly.
- Study notes: the replacement keeps the overall byte count constant by removing some original fields while inserting a new application collection, which is why the two static arrays are asserted equal in length.

## `sources/bpf-next/drivers/hid/bpf/progs/Mistel__MD770.bpf.c`
- Purpose: fixes the MD770 NKRO interface so additional simultaneous keys are reported as variables instead of an array, allowing the second interface to function.
- Important symbols/config: `VID_HOLTEK`, `PID_MD770`, `RDESC_SIZE 203`, and the single-byte patch target `data[201]`.
- Dependencies: descriptor-only fix; no helper macros beyond the base HID-BPF headers.
- Integration role: `hid_rdesc_fixup_mistel_md770` changes the second byte of the final `Input` item from `0x00` to `0x02` when present; `probe` binds only to the 203-byte descriptor.
- Risks: the fix assumes the malformed item remains at byte 200/201; no validation of surrounding descriptor contents is performed, so a different 203-byte descriptor variant could be patched incorrectly.
- Study notes: comments include the full original report descriptor and point directly at the NKRO report’s broken `Input (Data,Arr,Abs)` declaration.

## `sources/bpf-next/drivers/hid/bpf/progs/Rapoo__M50-Plus-Silent.bpf.c`
- Purpose: enables two side buttons on the Rapoo M50 by widening the mouse button usage range from 3 to 5.
- Important symbols/config: `VID_RAPOO`, `PID_M50`, `RDESC_SIZE 186`, and patch byte `data[17]`.
- Dependencies: descriptor-only; uses only core HID-BPF helpers.
- Integration role: `hid_rdesc_fixup_rapoo_m50` flips the button `Usage Maximum` byte from `0x03` to `0x05`; `probe` binds only to the 186-byte descriptor.
- Risks: single-byte blind patch with no structural guard beyond total descriptor length; if another interface shares the same size but different layout, the patch would be unsafe.
- Study notes: the report already allocates 5 button bits, so the descriptor bug is only the exposed usage range, making this a minimal but high-impact fix.

## `sources/bpf-next/drivers/hid/bpf/progs/TUXEDO__Sirius-16-Gen1-and-Gen2.bpf.c`
- Purpose: event-layer filter that suppresses unintended `F13` key presses from a TUXEDO laptop keyboard by zeroing both array-based and bitfield-based encodings.
- Important symbols/config: single `HID_DEVICE` match `(0x048D, 0x8910)`, `expected_length 37`, `expected_report_id 1`, and hardcoded target usage `0x68` (`F13`).
- Dependencies: only `HID_BPF_DEVICE_EVENT`; no probe function and no descriptor fixup.
- Integration role: `ignore_key_fix_event` checks report size and ID, clears `0x68` from the first six-key rollover array (`data[3..8]`), and clears bit 0 in `data[22]` for the additional-key bitmap path.
- Risks: assumes a very specific 37-byte keyboard report format; without a probe gate, applicability rests entirely on `HID_BPF_CONFIG`; the bitfield clear is hardcoded and only correct if the 7th+ key bitmap starts where comments describe.
- Study notes: this file is unusual in the set because it operates purely on live events and does not expose a `probe` section.

## `sources/bpf-next/drivers/hid/bpf/progs/Thrustmaster__TCA-Yoke-Boeing.bpf.c`
- Purpose: hides a bogus axis-like input on the TCA Yoke Boeing by converting two vendor-defined input items from data to constant.
- Important symbols/config: device VID/PID, expected descriptor size `148`, and patched input bytes at offsets `91` and `104` once corresponding `0x81` tags are found.
- Dependencies: descriptor-only; no report-helper macros.
- Integration role: `hid_fix_rdesc_tca_yoke` first checks descriptor length and basic descriptor identity, then changes the two vendor-defined input fields from `0x02` to `0x03`; `probe` only rejects already-fixed descriptors by inspecting `ctx->rdesc[91]`.
- Risks: `probe` does not explicitly validate descriptor size or set success on the good path, so correctness depends on surrounding HID-BPF defaults; only partial identity checks are performed before patching.
- Study notes: comments explain that this is a “short version” fix that edits only two fields rather than replacing the entire descriptor, targeting the unwanted `ABS_MISC`-like exposure.

## `sources/bpf-next/drivers/hid/bpf/progs/Trust__Philips-SPK6327.bpf.c`
- Purpose: fixes a keyboard whose modifier byte is declared as an array, causing all modifiers to collapse to left shift behavior.
- Important symbols/config: Trust VID/PID, interface size check `169`, and patch byte `data[101]`.
- Dependencies: descriptor-only.
- Integration role: `hid_fix_rdesc` changes `Input Array` to `Input Variable` by rewriting `0x00 -> 0x02` at byte 101; `probe` applies only to the 169-byte interface and excludes the 62-byte companion interface.
- Risks: patch has no additional structure validation beyond descriptor size; byte offset is interface-version-specific.
- Study notes: the file is intentionally minimal and documents the exact user-visible symptom rather than reproducing the full descriptor.

## `sources/bpf-next/drivers/hid/bpf/progs/WALTOP__Batteryless-Tablet.bpf.c`
- Purpose: full descriptor replacement plus pen event normalization for a Waltop tablet, adding a secondary barrel switch, correcting tilt ranges, and remapping pressure to a more usable curve.
- Important symbols/config: `EXPECTED_RDESC_SIZE 335`, `PEN_REPORT_ID 16`, button bit masks (`TIP_SWITCH`, `BARREL_SWITCH`, `SECONDARY_BARREL_SWITCH`), `last_button_state`, and the helper functions `bitwidth32`, `floor_log2_32`, `scaled_log2`.
- Dependencies: replaces the entire descriptor with `fixed_rdesc`; event logic depends on the new descriptor layout and on BPF builtins like `__builtin_clzg`.
- Integration role: `hid_fix_rdesc` unconditionally copies the fixed descriptor and returns its size; `waltop_fix_events` rewrites ambiguous pen-button combinations into `Secondary Barrel Switch` when possible and rescales pressure, linearly for low values and logarithmically above ~102.
- Risks: full-descriptor replacement is brittle if firmware packet formats differ from the documented one; the secondary-button reinterpretation is based on behavioral inference, not confirmed device semantics; pressure remapping is heuristic and changes input feel.
- Study notes: this is the most algorithmic file in the set, with actual signal processing for pressure rather than only descriptor surgery; comments explicitly acknowledge uncertainty around whether the physical button might really be an eraser/invert path.

## `sources/bpf-next/drivers/hid/bpf/progs/Wacom__ArtPen.bpf.c`
- Purpose: smooths every-other-event pressure reporting for the Wacom Art Pen on supported devices by interpolating odd frames.
- Important symbols/config: `ART_PEN_ID 0x0804`, supported device table `devices[]`, runtime-selected global `params`, `PEN_REPORT_LEN 64`, and state variables `odd` / `prev_pressure`.
- Dependencies: event-only logic, but `probe` allocates a `hid_bpf_ctx` to read the real device product ID and choose offsets from `devices[]`.
- Integration role: `probe` matches `(pid, rdesc_len)` against known parameter sets and stores the active report layout in global `params`; `artpen_pressure_interpolate` rejects non-matching report IDs or non-Art-Pen tool types, resets on tip-up, and on odd in-contact frames replaces pressure with the mean of current and previous values.
- Risks: `params` is mutable global state populated by probe, so this design assumes one compatible parameter set per loaded program instance; only one device layout is currently listed; interpolation intentionally adds one-event lag on alternating frames.
- Study notes: offset access is abstracted through `get_u8`/`get_u16`, but the logic still assumes byte-aligned fields; the code explicitly guards all offsets against the fixed 64-byte verifier-friendly window.

## `sources/bpf-next/drivers/hid/bpf/progs/XPPen__ACK05.bpf.c`
- Purpose: forces the ACK05 remote into raw/vendor mode, disables the default keyboard/stylus descriptors, appends synthetic raw pad/battery descriptors, and forwards normalized raw events.
- Important symbols/config: `HID_BPF_ASYNC_MAX_CTX 1`, descriptor sizes `102/177/109/36`, report IDs `PAD_REPORT_ID 6`, `RAW_PAD_REPORT_ID 0xf0`, `RAW_BATTERY_REPORT_ID 0xf2`, `VENDOR_REPORT_ID 2`, `last_button_state`, and async helper `switch_to_raw_mode`.
- Dependencies: uses `hid_report_helpers.h` plus `hid_bpf_async.h`; raw-mode enabling depends on sending a vendor output report (`magic_0`) via `hid_bpf_hw_output_report`.
- Integration role: `ack05_fix_rdesc` appends `fixed_rdesc_vendor` after the original 36-byte vendor descriptor so output reports keep working, while all other descriptors are replaced with disabled placeholders and renamed; `probe` initializes async state and immediately attempts the raw-mode switch on the vendor interface; `ack05_fix_events` forwards raw pad/battery subreports and retriggers raw-mode switching after reconnect notifications.
- Risks: raw-mode activation is based on opaque magic bytes and delayed async retries; descriptor appending instead of replacement assumes the original output-report layout must remain intact; comments admit ambiguity in multi-button firmware-mode key combinations, but the active path avoids that by preferring raw mode.
- Study notes: this file is the only one here using asynchronous HID-BPF callbacks; the synthetic vendor descriptor includes a stylus-like battery report specifically to avoid direct kernel battery polling.
