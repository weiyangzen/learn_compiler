# Research: sources/bpf-next/include/linux/auxiliary_bus.h

Source group: `group-003743-280c4fcde8de`
Grouped report: `Docs/researches/groups/group-003743-280c4fcde8de_research.md`

## `sources/bpf-next/include/linux/auxiliary_bus.h`
- Purpose: public kernel API for the auxiliary bus, defining both auxiliary devices and auxiliary drivers plus registration/lifecycle helpers.
- Important symbols/config: `struct auxiliary_device` embeds `struct device`, a logical `name`, numeric `id`, and sysfs IRQ tracking state (`xarray`, `mutex`, `irq_dir_exists`); `struct auxiliary_driver` mirrors standard driver-model callbacks (`probe`, `remove`, `shutdown`, `suspend`, `resume`) and carries an `id_table`.
- Dependencies: includes `<linux/device.h>` and `<linux/mod_devicetable.h>`; relies on core driver model, module infrastructure, `KBUILD_MODNAME`, sysfs, xarray, mutexes, and PM types.
- Integration role: provides both low-level registration (`auxiliary_device_init/add/delete/uninit`, `__auxiliary_driver_register`) and higher-level creators (`auxiliary_device_create`, devm variants); helper macros bind names to the module and reduce driver boilerplate (`module_auxiliary_driver`).
- Risks/study notes: lifecycle rules are explicit and important: parent drivers own memory, must provide a valid release callback, and must call delete then uninit; `auxiliary_device_uninit()` destroys the sysfs mutex and drops the device ref, so double-uninit or wrong ordering would be dangerous.
