# Research: sources/bpf-next/drivers/hwmon/fschmd.c

Source group: `group-001883-c9b2b972bfb2`
Grouped report: `Docs/researches/groups/group-001883-c9b2b972bfb2_research.md`

## `sources/bpf-next/drivers/hwmon/fschmd.c`
- Purpose: merged Fujitsu Siemens I2C hwmon driver for multiple board-management chips, plus an integrated watchdog character device implementation.
- Important symbols/configuration: large register tables (`FSCHMD_REG_*`) parameterized by `enum chips` describe per-model layouts; `struct fschmd_data` combines hwmon cache and watchdog state; DMI-derived scaling (`dmi_mult`, `dmi_offset`, `dmi_vref`) calibrates voltage readings on newer chips.
- Dependencies: SMBus byte access, DMI table walking, hwmon sysfs helpers, miscdevice/watchdog ioctl ABI, kref/list/mutex management for watchdog lifetime, and explicit device file creation/removal instead of the newer hwmon info API.
- Integration role: `detect()` matches three-character chip IDs, `probe()` loads DMI scaling if needed, creates only the sensor files supported by the detected chip and enabled sensors, registers hwmon, then tries to allocate one of several watchdog misc minors and seeds a default timeout.
- Risks and study notes: this file has two subsystems intertwined, so detach/lifetime paths are delicate; watchdog open/release uses a global list plus `kref`, and probe/remove carefully coordinate misc registration with `watchdog_data_mutex`; some chips lack documented temp-limit or fan-min registers, and the code special-cases them extensively; the driver actively clears temp/fan alarm bits in hardware when conditions disappear, so reads have side-effect-like behavior on chip status.
