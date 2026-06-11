# Research: sources/bpf-next/drivers/tee/optee/device.c

Source group: `group-003360-44bf9d4a414e`
Grouped report: `Docs/researches/groups/group-003360-44bf9d4a414e_research.md`

## `sources/bpf-next/drivers/tee/optee/device.c`
- Purpose: discovers pseudo-TA-advertised client devices and registers them on the Linux TEE bus.
- Important symbols/config: `__optee_enumerate_devices()` opens a client context, opens the device-enumeration PTA session, fetches UUID lists via `PTA_CMD_GET_DEVICES_*`, allocates kernel SHM, and registers `tee_client_device` instances named `optee-ta-<uuid>`; devices discovered via `PTA_CMD_GET_DEVICES_SUPP` get a `need_supplicant` sysfs file.
- Dependencies: generic TEE client API, UUID handling, TEE bus/device registration, and the OP-TEE device-enumeration PTA.
- Integration role: turns secure-world advertised services into Linux device objects that other kernel drivers can bind to.
- Risks: enumeration treats missing PTA as non-fatal; errors from invoke are collapsed to `-EINVAL` except for storage/RPMB absence (`-ENODEV`). Cleanup relies on unregistering devices by name prefix.
- Study notes: this is a pure discovery layer. The two-stage buffer sizing via `TEEC_ERROR_SHORT_BUFFER` style behavior in `get_devices()` is the key protocol pattern.
