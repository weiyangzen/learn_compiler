# Research: sources/bpf-next/include/linux/spi/offload/provider.h

Source group: `group-003814-19aee54b28b9`
Grouped report: `Docs/researches/groups/group-003814-19aee54b28b9_research.md`

## `sources/bpf-next/include/linux/spi/offload/provider.h`
Provider-side SPI offload API. It offers `devm_spi_offload_alloc()`, a trigger-registration path, and the trigger ops table used to match/request/validate/enable/disable provider-defined trigger sources. `spi_offload_trigger_info` binds a provider `fwnode`, callback table, and private state. Integration role is for SPI controller drivers exposing hardware offload capabilities to consumers. Study note: matching is fwnode-based and argument-driven, so provider implementations own policy for when a trigger instance can satisfy a consumer request.
