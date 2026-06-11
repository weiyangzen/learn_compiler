# Research: sources/bpf-next/drivers/remoteproc/qcom_pil_info.h

Source group: `group-003135-d6bf4b6426bd`
Grouped report: `Docs/researches/groups/group-003135-d6bf4b6426bd_research.md`

## `sources/bpf-next/drivers/remoteproc/qcom_pil_info.h`
- Purpose: tiny public header exposing the PIL relocation-info publishing API.
- Important symbols/config: declaration of `qcom_pil_info_store(const char *image, phys_addr_t base, size_t size)`.
- Dependencies/integration: consumed by Qualcomm PIL/remoteproc loaders that want to record relocated image metadata.
- Risks/study notes: header is ABI-thin; semantics live entirely in `qcom_pil_info.c`, especially the 8-byte image name truncation and global shared table behavior.
