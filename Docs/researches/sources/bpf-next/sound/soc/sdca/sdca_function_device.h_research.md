# Research: sources/bpf-next/sound/soc/sdca/sdca_function_device.h

Source group: `group-004383-4db0184d1be9`
Grouped report: `Docs/researches/groups/group-004383-4db0184d1be9_research.md`

## `sources/bpf-next/sound/soc/sdca/sdca_function_device.h`
- Purpose: Internal wrapper type for SDCA auxiliary devices.
- Key symbols: `struct sdca_dev` embeds `struct auxiliary_device` plus `struct sdca_function_data`; `auxiliary_dev_to_sdca_dev()` is the container helper.
- Dependencies/integration: only supports the function-device management layer; no policy, just object layout.
- Risks/study notes: storing `sdca_function_data` inside the auxiliary wrapper means lifetime and ownership need to stay aligned with auxiliary-device teardown.
