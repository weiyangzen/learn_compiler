# Research: sources/bpf-next/include/linux/surface_aggregator/controller.h

Source group: `group-003817-2272506a7e30`
Grouped report: `Docs/researches/groups/group-003817-2272506a7e30_research.md`

## `sources/bpf-next/include/linux/surface_aggregator/controller.h`
- Purpose: top-level SSAM controller API for SAM request/response transport and EC event notification; sits above `serial_hub.h` and exposes the controller handle, synchronous request helpers, and notifier registration.
- Important symbols/config: `ssam_request`, `ssam_response`, `ssam_request_sync`, `ssam_request_spec{,_md}`, `ssam_event{,_registry,_id}`, `ssam_event_notifier`; flags split protocol behavior (`SSAM_REQUEST_HAS_RESPONSE`, `SSAM_REQUEST_UNSEQUENCED`, `SSAM_EVENT_SEQUENCED`, notifier stop/handled bits). Large macro families generate typed synchronous request wrappers, including multi-device and client-style patterns.
- Dependencies/integration: depends on Linux device/completion/types and the lower SSH transport types from `serial_hub.h` (`ssh_request`, `ssam_span`, message sizing macros). Drivers are expected to build request payloads with `ssam_request_write_data()`, submit via controller helpers, and use notifier APIs for EC-originated events.
- Risks/study notes: request lifetime is explicit and easy to misuse: buffers must outlive submission, `ssam_request_sync_wait()` must only follow successful submit, and response length validation is only enforced by some wrapper macros. The retry macro only retries `-ETIMEDOUT`/`-EREMOTEIO`; generated wrappers also assume exact response struct sizes, which is ABI-sensitive.
