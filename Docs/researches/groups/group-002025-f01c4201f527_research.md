## `sources/bpf-next/drivers/input/mouse/Makefile`
- Purpose: Kbuild wiring for `drivers/input/mouse`, mapping `CONFIG_MOUSE_*` options to objects and defining composite objects for multi-file drivers.
- Important configuration: `psmouse.o` is assembled from `psmouse-base.o synaptics.o focaltech.o` plus protocol-specific add-ons gated by `CONFIG_MOUSE_PS2_*`; `cyapatp.o` aggregates `cyapa.o cyapa_gen3.o cyapa_gen5.o cyapa_gen6.o`; `elan_i2c.o` conditionally pulls `elan_i2c_i2c.o` and/or `elan_i2c_smbus.o`.
- Dependencies/integration: This file is the build-time join point between Kconfig and the driver sources; `alps.o` and `byd.o` are optional extensions under the `psmouse` stack rather than standalone bus drivers.
- Risks/study notes: Composite object structure matters when tracing symbol ownership and init paths; for research, separate “standalone bus driver” files (`appletouch`, `bcm5974`, `cyapa`) from “psmouse protocol modules” (`alps`, `byd`).

## `sources/bpf-next/drivers/input/mouse/alps.c`
- Purpose: Full PS/2 ALPS touchpad protocol implementation, covering detection, protocol selection, hardware init, packet parsing, multitouch decoding, DualPoint trackstick support, passthrough PS/2 handling, reconnect/disconnect, and input-device registration.
- Important symbols/configuration: `alps_model_data[]` maps legacy signatures to `struct alps_protocol_info`; `alps_set_protocol()` is the central version switchboard for V1/V8 setup; packet handlers are split by generation (`alps_process_packet_v1_v2`, `_v3`, `_v4`, `_v6`, `_v7`, `_ss4_v2`); command/register access is abstracted by nibble tables (`alps_v3_nibble_commands`, etc.) plus `alps_command_mode_*`; `ALPS_*` flags drive features like DualPoint, interleaved PS/2, buttonpad, wheel, four-button layouts.
- Dependencies: Tight coupling to `psmouse` core (`psmouse->packet`, protocol hooks, reconnect/disconnect, `ps2_command()`), Linux input/MT APIs, DMI quirks, timers, workqueues, and trackpoint helpers. Header contracts come from `alps.h`, `psmouse.h`, `trackpoint.h`.
- Integration role: `alps_detect()` performs signature probing and rejects CS19 trackpoint-only devices so `trackpoint.c` can bind instead; `alps_init()` mutates the default `psmouse` relative device into an absolute/MT touchpad and may register secondary devices for trackstick (`dev2`) and passthrough PS/2 mouse (`dev3`).
- Risks: Extremely stateful protocol handling; many magic command sequences and per-generation packet formats mean regressions are easy when touching shared helpers. Multi-packet assembly, interleaved PS/2 recovery, and command-mode exit paths are especially failure-prone because a bad state can leave hardware unusable until reset/reboot.
- Study notes: Read in this order: protocol tables/flags, `alps_identify()`, `alps_set_protocol()`, generation-specific `hw_init`, then packet decode/report paths. The visible file also documents several empirical hardware quirks inline, which are important because behavior is not purely spec-driven.

## `sources/bpf-next/drivers/input/mouse/alps.h`
- Purpose: Shared protocol definitions and private driver state for the ALPS PS/2 implementation.
- Important symbols/configuration: Protocol version constants `ALPS_PROTO_V1..V9`; packet/coordinate macros for V7 and SS4/V8 decoding; `struct alps_protocol_info`, `struct alps_model_info`, `struct alps_nibble_commands`, `struct alps_fields`, and `struct alps_data`; quirk flag `ALPS_QUIRK_TRACKSTICK_BUTTONS`.
- Dependencies: Exposes Linux MT types via `<linux/input/mt.h>` and assumes `struct psmouse`/`struct input_dev` from included users. `alps.c` relies on these layout contracts for function pointers, packet staging buffers, timers, and cached device characteristics.
- Integration role: Acts as the internal ABI between detection/init code and per-protocol decode/report logic; many macros encode on-wire packet fields directly, so header correctness affects runtime parsing.
- Risks/study notes: Macro-heavy bit extraction is difficult to validate by inspection; `struct alps_data` is the key object to understand lifecycle, because it holds both hardware capabilities and live parser state (`multi_packet`, `second_touch`, `timer`, function pointers).

## `sources/bpf-next/drivers/input/mouse/amimouse.c`
- Purpose: Minimal Amiga platform mouse driver using vertical blank IRQs and Amiga custom chip registers.
- Important symbols/configuration: Global last-position state `amimouse_lastx/lasty`; `amimouse_interrupt()` reads `amiga_custom.joy0dat` and `potgor`, computes wrapped deltas, and reports `REL_X/REL_Y` plus three buttons; `amimouse_open()/close()` manage `IRQ_AMIGA_VERTB`.
- Dependencies: Platform-only code via `<asm/amigahw.h>`, `<asm/amigaints.h>`, `ciaa`, and `amiga_custom`; input core and platform driver registration.
- Integration role: Registers a single `input_dev` through `module_platform_driver_probe()`, with no custom PM or reconnect logic; this is a hardware-specific leaf driver.
- Risks/study notes: Motion decoding depends on 8-bit wraparound math and periodic IRQ sampling, so missed interrupts or hardware timing issues can manifest as jumps. Button polarity is hardware-derived and not abstracted.

## `sources/bpf-next/drivers/input/mouse/appletouch.c`
- Purpose: USB driver for older Apple touchpads (Fountain/Geyser generations), converting raw sensor matrices into single-pointer absolute events with coarse finger-count reporting.
- Important symbols/configuration: `struct atp_info` describes per-generation sensor geometry, transfer length, callback, and fuzz; `atp_table[]` binds specific Apple USB product IDs; module params `threshold` and `debug`; `atp_geyser_init()` switches newer devices into raw-sensor report mode; `atp_complete_geyser_1_2()` and `_3_4()` are the main URB parsers.
- Dependencies: USB input stack, interrupt URBs, workqueue reinit path, and input ABS/KEY reporting. The driver uses generation-specific data reordering and a smoothing pipeline in `atp_calculate_abs()`.
- Integration role: Probe allocates one input device and one interrupt URB, then reports `ABS_X/Y`, `ABS_PRESSURE`, `BTN_TOUCH`, `BTN_LEFT`, and `BTN_TOOL_*TAP`. Suspend/resume/reset-resume re-submit or recover the URB and mode switch.
- Risks: The touch model is heuristic, not true MT; finger counting is inferred from sensor “humps,” so edge cases are expected. Geyser 3/4 devices require periodic reinitialization after idle to stop packet floods, which is a strong sign of device-specific behavioral fragility.
- Study notes: Focus on `atp_info` geometry, the sensor reordering logic, then `atp_calculate_abs()` smoothing/centroid math; that is the core algorithmic value of the file.

## `sources/bpf-next/drivers/input/mouse/atarimouse.c`
- Purpose: Atari m68k mouse driver that forwards already-decoded relative packets from low-level keyboard/ACIA support into the input subsystem.
- Important symbols/configuration: Module parameter `mouse_threshold[2]`; global `atamouse_dev`; `atamouse_interrupt(char *buf)` decodes button bits and `dx/dy`; `atamouse_open()` programs IKBD mouse mode and installs `atari_input_mouse_interrupt_hook`.
- Dependencies: Atari platform keyboard/mouse infrastructure from `<asm/atarikb.h>` and `<asm/atariints.h>`; input core; optional `FIXED_ATARI_JOYSTICK` path for third-button support.
- Integration role: Simpler than `amimouse`: there is no platform bus probe, just module init/exit with machine checks and a single globally registered input device.
- Risks/study notes: The driver assumes low-level code already handled framing and interrupt delivery. Because the hook is global, reasoning about concurrent users and teardown order matters more than packet parsing complexity.

## `sources/bpf-next/drivers/input/mouse/bcm5974.c`
- Purpose: USB multitouch driver for Apple BCM5974/Wellspring-era trackpads, with separate button and trackpad transports and MT slot reporting.
- Important symbols/configuration: Large USB product ID table and `bcm5974_config_table[]` encode per-model endpoints, packet header sizes, finger block sizes, mode-switch control message parameters, and coordinate/pressure/orientation ranges. `struct tp_finger` is a packed/aligned on-wire layout; `report_tp_state()` parses finger blocks into MT slots; `bcm5974_wellspring_mode()` performs raw-mode switching.
- Dependencies: USB/HID coexistence, input MT APIs, autosuspend/PM, workqueue mode reset, and coherent DMA-backed URBs for button and trackpad endpoints.
- Integration role: `probe` selects a device config by product ID, allocates URBs/buffers, configures the input device as a buttonpad-capable MT device, and defers raw-mode switching until `open`/resume traffic start. This avoids conflicts with the generic HID stack on the shared composite device.
- Risks: Mode switching is timing-sensitive; the explicit `mode_reset_work` exists because control responses may be ignored unless the device is toggled back to normal mode and delayed. Packet parsing is binary-layout-sensitive, so any struct/macro drift is effectively an ABI bug.
- Study notes: The most important abstractions are `bcm5974_config`, `get_tp_finger()`, `report_tp_state()`, and the traffic lifecycle (`start_traffic`/`pause_traffic`). Type1 uses a separate button URB; later types fold button state into touchpad packets.

## `sources/bpf-next/drivers/input/mouse/byd.c`
- Purpose: PS/2 BYD touchpad driver using vendor-specific initialization to enable absolute packets while still consuming relative-motion packets.
- Important symbols/configuration: Many `BYD_CMD_SET_*` constants mirror reverse-engineered Windows commands; `BYD_PACKET_*` constants classify packet types; `byd_reset_touchpad()` sends the full initialization sequence, disables built-in gestures, and enables absolute mode; `byd_process_byte()` handles 4-byte packets and synthesizes absolute coordinates from absolute-start and relative-motion data.
- Dependencies: `psmouse`/`libps2` core, Linux input ABS/KEY APIs, timers, and `byd.h` entrypoints.
- Integration role: `byd_detect()` verifies a signature via repeated `SETRES`/`GETINFO`; `byd_init()` resets the device, installs protocol hooks, changes the default mouse capabilities to absolute touchpad semantics, and disables relative reporting on the input device.
- Risks: The implementation is explicitly reverse-engineered and heuristic. Absolute position is only trusted at touch start; subsequent coordinates are integrated from velocity using fixed `BYD_DT`, so drift and discontinuities are intrinsic risks. Many gesture packet codes are defined but currently treated as unrecognized bad packets.
- Study notes: The timer-based `byd_clear_touch()` behavior is part of the UX model, not just cleanup: it clears touch state after inactivity and recenters the internal absolute cursor to reduce awkward button-press behavior.

## `sources/bpf-next/drivers/input/mouse/byd.h`
- Purpose: Minimal internal header exposing `byd_detect()` and `byd_init()` for the `psmouse` stack.
- Important symbols/configuration: Only two function declarations and include guard.
- Dependencies/integration: Lets the main PS/2 mouse code conditionally compile and call the BYD protocol module.
- Risks/study notes: No shared structs or macros here; almost all protocol knowledge is intentionally private to `byd.c`.

## `sources/bpf-next/drivers/input/mouse/cyapa.c`
- Purpose: Core Cypress APA I2C/SMBus trackpad driver handling generation detection (Gen3/5/6), power management, IRQ-driven event delivery, firmware update, calibration/baseline sysfs, and input-device creation.
- Important symbols/configuration: Bus helpers `cyapa_i2c_read/write()`; state detection pipeline `cyapa_get_state()`, `cyapa_poll_state()`, `cyapa_check_is_operational()`, `cyapa_detect()`; lifecycle functions `cyapa_initialize()` and `cyapa_reinitialize()`; runtime/system PM hooks; sysfs attributes `firmware_version`, `product_id`, `update_fw`, `baseline`, `calibrate`, `mode`, plus power tuning attributes. Behavior is delegated through `cyapa->ops` to generation-specific implementations from other compilation units.
- Dependencies: I2C/SMBus, regulator control, runtime PM, IRQ threading, firmware loader, ACPI/OF matching, MT input APIs, and generation ops declared in `cyapa.h` and implemented in `cyapa_gen3/5/6.c`.
- Integration role: This file is the common policy/orchestration layer for the composite `cyapatp` object from the Makefile. It owns device detection, chooses the right `cyapa_dev_ops`, creates the input device only when the hardware is operational, and keeps the device bound even in bootloader mode so sysfs recovery and firmware update remain possible.
- Risks: Concurrency is nontrivial: command IRQs, touch IRQs, firmware update, PM transitions, and reinitialization all serialize through `state_sync_lock` and per-generation command state. Error recovery can recreate the input device or power-cycle the device, so lifetime assumptions must be checked carefully.
- Study notes: Read this as a framework file, not the full protocol implementation. The key is to separate common lifecycle/PM/sysfs logic here from generation-specific wire protocol and report parsing in the other `cyapa_gen*.c` files that are referenced but not shown.

## `sources/bpf-next/drivers/input/mouse/cyapa.h`
- Purpose: Shared protocol, state, and ops definitions for the Cypress APA driver family.
- Important symbols/configuration: Generation IDs, SMBus/I2C command encoding macros, Gen3 bootloader/operational register definitions, power-mode constants, PIP protocol constants, `CYAPA_MAX_MT_SLOTS`, `enum cyapa_state`, `enum cyapa_pm_stage`, `struct cyapa_dev_ops`, command-state structs, and the main `struct cyapa`.
- Dependencies: Exposes the internal contract between `cyapa.c` and generation-specific implementation files, including firmware-update hooks, IRQ handlers, power-mode setters, and command/response helpers.
- Integration role: This header is effectively the internal ABI for the whole `cyapatp` composite driver; fields like `ops`, `cmd_states`, `dev_pwr_mode`, geometry, and firmware metadata are populated across multiple translation units.
- Risks/study notes: Many macros directly encode protocol framing and register semantics, so they are part of the wire-level contract. `struct cyapa_dev_ops` is the key abstraction boundary: understanding which responsibilities are common vs per-generation starts there.
