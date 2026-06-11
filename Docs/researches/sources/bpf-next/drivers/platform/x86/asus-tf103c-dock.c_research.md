# Research: sources/bpf-next/drivers/platform/x86/asus-tf103c-dock.c

Source group: `group-003081-1408909074bb`
Grouped report: `Docs/researches/groups/group-003081-1408909074bb_research.md`

## `sources/bpf-next/drivers/platform/x86/asus-tf103c-dock.c`
- Purpose: platform/I2C driver for the Asus TF103C keyboard dock EC, bridging four dock-side I2C functions: EC command channel, interrupt channel, keyboard, and touchpad.
- Important symbols/config:
  - `fnlock` module param flips default top-row behavior and is runtime-toggleable via `AltGr + Esc`.
  - `struct tf103c_dock_data` is the central state container for GPIOs, nested IRQ plumbing, HID/input devices, hotplug state, and keyboard packet scratch buffer.
  - Hardcoded protocol constants define EC commands, keyboard packet/register formats, interrupt packet bits, and GPIO lookup wiring for this one board family.
  - `tf103c_dock_kbd_hid_desc` reconstructs a HID report descriptor because the real descriptor is not retrieved from firmware.
- Dependencies/integration:
  - Uses ACPI/DMI gating to bind only on `TF103C`.
  - Integrates with GPIO, I2C, HID, input, irqdomain, workqueue, PM, and software-node property APIs.
  - Creates an `elan_i2c` child client for the touchpad and a synthetic HID device for keyboard reports; top-row keys bypass HID and go through a separate `input_dev`.
- Integration role:
  - Translates dock interrupt packets into nested touchpad IRQs, keyboard HID input, SCI/SMI events, and dock presence transitions.
  - Manages dock power, USB enablement, and suspend/resume reinitialization.
- Risks:
  - Protocol is heavily reverse-engineered and table-driven; unknown packet values only log warnings.
  - Several paths assume single-threaded sequencing via IRQ disable/workqueue comments rather than explicit locking.
  - The visible snippet shows malformed/incomplete vendor/product assignments for `dock->input->id`, so either the excerpt is damaged or that region would not compile as shown.
- Study notes:
  - Read in order: probe/setup, HPD enable/disable flow, `tf103c_dock_irq()`, then keyboard top-row handling (`0x11/0x13/0x14` packet split).
  - The most nonstandard part is the hybrid HID model: standard key reports go through HID, special-row behavior is intercepted and rewritten locally.
