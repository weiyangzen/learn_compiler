# Research: sources/bpf-next/drivers/fsi/fsi-scom.c

Source group: `group-001304-ca21238ba8ae`
Grouped report: `Docs/researches/groups/group-001304-ca21238ba8ae_research.md`

## `sources/bpf-next/drivers/fsi/fsi-scom.c`
Purpose: FSI client driver exposing IBM SCOM access as a character device, with both simple `read`/`write` by file offset and ioctl-based raw access/reset paths.

Important symbols: `struct scom_device` holds `fsi_dev`, `cdev`, mutex, and `dead` flag. Low-level helpers `__put_scom()`/`__get_scom()` talk to `SCOM_DATA{0,1}_REG`, `SCOM_CMD_REG`, and `SCOM_STATUS_REG`; `raw_*` select direct vs indirect XSCOM encodings; `handle_fsi2pib_status()` and `handle_pib_status()` translate hardware status into Linux errno. `scom_ioctl()` serves `FSI_SCOM_CHECK/READ/WRITE/RESET`, while `scom_probe()` allocates a minor via `fsi_get_new_minor()` and registers `/dev/scomN`.

Dependencies/integration: built on the FSI bus/core (`struct fsi_device`, `fsi_device_read/write`, `fsi_driver`, `fsi_cdev_type`) plus UAPI definitions from `<uapi/linux/fsi.h>` for raw access structs and reset flags. It integrates as engine type `FSI_ENGID_SCOM` and OF compatible `ibm,fsi2pib`.

Risks/study notes: indirect form-0 write/read does extra status interpretation through encoded data bits, while form-1 writes allow a different address/data packing and form-1 reads are rejected with `-ENXIO`. User ABI is strict: read/write length must be exactly `sizeof(u64)`, and the file offset is treated as the SCOM address. Removal is race-aware via `dead` + mutex, but callers should note raw ioctl paths can expose partial hardware status without the higher-level errno mapping.
