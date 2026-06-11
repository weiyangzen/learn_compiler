# Research: sources/bpf-next/drivers/target/target_core_pscsi.h

Source group: `group-003358-9e675b381a62`
Grouped report: `Docs/researches/groups/group-003358-9e675b381a62_research.md`

## `sources/bpf-next/drivers/target/target_core_pscsi.h`
Defines the private data structures and constants for the `pscsi` backend.

Important symbols: version/timeouts (`PSCSI_VERSION`, `PS_RETRY`, `PS_TIMEOUT_DISK`, `PS_TIMEOUT_OTHER`), config flags (`PDF_HAS_*`), `struct pscsi_dev_virt`, `struct pscsi_hba_virt`, and the `phv_modes_t` mode enum controlling whether the backend references a virtual host id or an attached low-level `Scsi_Host`.

Dependencies are target-core base types, kernel cacheline alignment macros, and forward declarations for `struct file`, `struct scsi_device`, and `struct Scsi_Host`.

Integration role: `pscsi_dev_virt` embeds `struct se_device`, so the `.c` file can recover backend-private state with `container_of`. The flag bits drive configfs parameter validation and attach/configure logic.

Risks/study notes: the header itself is straightforward, but understanding which fields are valid in which mode matters; `pdv_bdev_file`, `pdv_sd`, and `pdv_lld_host` have distinct ownership/release paths. The `PDF_HAS_VPD_*` flags are defined here but VPD persistence is mainly handled in the `.c` file.
