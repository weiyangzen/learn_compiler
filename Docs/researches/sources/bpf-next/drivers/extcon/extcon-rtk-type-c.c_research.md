# Research: sources/bpf-next/drivers/extcon/extcon-rtk-type-c.c

Source group: `group-001285-4b70837d856e`
Grouped report: `Docs/researches/groups/group-001285-4b70837d856e_research.md`

## `sources/bpf-next/drivers/extcon/extcon-rtk-type-c.c`
Purpose: Realtek SoC-specific USB Type-C controller driver implemented as an extcon provider plus optional Type-C port, with direct MMIO register programming, SoC-specific calibration tables, efuse overrides, and a software polling/state machine around CC attach/detach.

Important symbols/configuration:
- `struct type_c_cfg` and many static `rtd*_*_type_c_cfg` instances encode per-SoC CC resistor/vref/debounce tuning.
- `struct type_c_data` is large: MMIO base, extcon, IRQ, optional Kylin RD-control GPIO, current CC parameters, attach/orientation/mode state, delayed work, debugfs nodes, and optional `typec_port`.
- `detect_type_c_state()` is the key state machine. It inspects raw CC status bits under a spinlock, applies extra delays/debounce for ambiguous transitions, and decides host/device attach/detach and CC1/CC2 orientation.
- `host_device_switch()` consumes that state, flips between scanning for host vs device when idle, and calls `connector_attached()` / `connector_detached()` which update extcon properties/states and Type-C roles.
- `setup_type_c_parameter()` derives register values from SoC tables plus efuse (`usb-cal` or `usb-type-c-cal`) depending on SoC family.
- `extcon_rtk_type_c_init()` writes the hardware parameters, starts in device-detect mode, schedules work, and lazily registers a `typec_port` from a `connector` child node.

Dependencies/integration:
- Integrates MMIO hardware registers directly, extcon properties (`VBUS`, polarity, SS), optional GPIO control, `soc_device_match()` for SoC families, nvmem cells for calibration, debugfs for parameter/status dumps, and the Type-C class.
- DT match data is essential; probe fails if no per-SoC config is associated with the compatible string.
- PM hooks fully quiesce/re-init the controller around suspend/resume.

Risks:
- The driver mixes spinlocks with blocking delays (`msleep`) by unlocking/relocking conditionally; this is deliberate but complex and timing-sensitive.
- Several register programming paths ignore or minimally check prior request results; `devm_request_irq()` return is not checked immediately after call in probe.
- State machine correctness depends on hardware-specific magic delays (`300 ms`, `5 ms`, `50 ms`) and analog threshold tuning from tables/efuse.
- Uses direct `free_irq()` in remove despite devm-requested IRQ, plus explicit `gpiod_put()` on a GPIO acquired via `fwnode_gpiod_get_index()`, so lifecycle handling is mixed-style.

Study notes:
- This is not a generic Type-C controller driver; it is a board/SoC-tuned detection engine with extcon as the primary outward API.
- Read in three layers: per-SoC parameter setup, low-level CC detection (`detect_host`/`detect_device`), then policy/workflow (`host_device_switch` and extcon/typec updates).
