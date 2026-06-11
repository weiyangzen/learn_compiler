# Research: sources/bpf-next/drivers/leds/leds-nic78bx.c

Source group: `group-002066-f3d3e271288d`
Grouped report: `Docs/researches/groups/group-002066-f3d3e271288d_research.md`

## `sources/bpf-next/drivers/leds/leds-nic78bx.c`
- Purpose: ACPI/platform LED driver for four NI PXI user LEDs on NIC78BX hardware via I/O ports.
- Important symbols/config: register lock/unlock values, per-LED bit/mask definitions, static `nic78bx_leds[]`.
- Core behavior: `nic78bx_brightness_set()` updates a shared LED control port under spinlock, ensuring only one color bit within a user LED mask is active; probe requests I/O region, registers an action to relock the LED register on cleanup, registers LEDs, then unlocks the register.
- Integration role: ACPI-matched platform driver (`NIC78B3`) with direct port I/O.
- Dependencies: IORESOURCE_IO, `inb/outb`, platform resources, LED class.
- Risks/study notes: static LED array means per-device data pointers are overwritten if multiple devices ever appear; unlock happens only after LEDs register successfully.
