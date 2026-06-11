# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvfw/acr.h

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvfw/acr.h`
Firmware-layout header for ACR/WPR/LSB metadata. It defines multiple WPR header versions, LSB signature/header variants, and `flcn_acr_desc` structures describing protected regions, VPR, and firmware blob placement, alongside dump-function prototypes. Integration role is binary ABI documentation for parsing secure firmware blobs; risk is packed layout drift across firmware generations and lack of `__packed` on many structs that appear wire-format sensitive.
