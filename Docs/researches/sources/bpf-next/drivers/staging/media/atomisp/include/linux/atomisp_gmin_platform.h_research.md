# Research: sources/bpf-next/drivers/staging/media/atomisp/include/linux/atomisp_gmin_platform.h

Source group: `group-003319-cffd7cfeda81`
Grouped report: `Docs/researches/groups/group-003319-cffd7cfeda81_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/include/linux/atomisp_gmin_platform.h`
- Purpose: narrow GMIN-specific platform interface for registering/removing AtomISP I2C sensor subdevices and retrieving board-specific platform data.
- Important symbols/configuration: `atomisp_register_i2c_module`, `atomisp_gmin_remove_subdev`, `gmin_get_var_int`, and `gmin_camera_platform_data`.
- Dependencies: builds directly on `atomisp_platform.h` and its `camera_sensor_platform_data` / CSI format abstractions.
- Integration role: sensor drivers like OV2722 call into this layer during probe/remove to obtain ACPI/GMIN wiring and to register themselves with the AtomISP media topology.
- Risks and study notes: this file is declaration-only, so lifetime/error semantics are external; sensor drivers assume the returned platform data has working callback pointers, making this a critical but weakly typed integration seam.
