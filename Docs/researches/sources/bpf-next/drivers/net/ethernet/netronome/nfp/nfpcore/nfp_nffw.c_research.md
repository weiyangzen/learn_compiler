# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_nffw.c

Source group: `group-002607-53862780c733`
Grouped report: `Docs/researches/groups/group-002607-53862780c733_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_nffw.c`
- Purpose: reads the `nfp.nffw` firmware-info resource and extracts firmware/MIP locations.
- Important symbols/configuration: versioned on-device structures for V1/V2 `meinfo`/`fwinfo`; helpers decode init/version/loaded bits and MIP address fields; `nfp_nffw_info_open()` acquires and copies the resource; `nfp_nffw_info_mip_first()` returns the first loaded firmware’s MIP CPP ID and address, fixing MU-direct access bits when needed.
- Dependencies/integration: layered on `nfp_resource_*`, generic CPP reads, and MU locality information from `nfp_cpp_mu_locality_lsb()`. Used by `nfp_mip.c`.
- Risks: supports only resource versions up to `NFFW_INFO_VERSION_CURRENT`. If firmware leaves the init flag clear or publishes a newer layout, callers only see `-EIO`/failure.
- Study notes: this is a compact firmware ABI decoder; the version-switching helper is the main compatibility point.
