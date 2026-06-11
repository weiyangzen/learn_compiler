# Research: sources/bpf-next/drivers/tty/serdev/core.c

Source group: `group-003376-275a30622ffc`
Grouped report: `Docs/researches/groups/group-003376-275a30622ffc_research.md`

## `sources/bpf-next/drivers/tty/serdev/core.c`
- **Purpose:** Implements the serial device bus: controller/device allocation, registration, matching, enumeration from OF/ACPI, runtime PM, and synchronous/asynchronous write helpers.
- **Important symbols/config:** `serdev_bus_type`, `serdev_device_add/remove/open/close/write*`, `serdev_controller_alloc/add/remove`, `__serdev_device_driver_register()`, `ctrl_ida`, `is_registered`.
- **Dependencies:** Linux device model/bus core, OF and ACPI enumeration, runtime PM, PM domains, completions/mutexes, x86 Apple quirk support, `linux/serdev.h`.
- **Integration role:** Sits between controller providers and client drivers. Controllers register on the `"serial"` bus; child serdev devices are instantiated from DT/ACPI and then matched to `serdev_device_driver` instances.
- **Risks:** Only one slave per controller is supported (`ctrl->serdev` singleton). `serdev_device_write()` depends on controller callbacks correctly invoking `serdev_device_write_wakeup()`. Enumeration behavior differs by firmware model and includes quirks/blacklists.
- **Study notes:** Key flows are controller registration (`serdev_controller_add()`), enumeration (`of_serdev_register_devices()` / `acpi_serdev_register_devices()`), and client I/O (`serdev_device_write()` loop with completion-based backpressure).
