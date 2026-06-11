# Research: sources/bpf-next/drivers/net/wireless/ath/wil6210/wil_platform.h

Source group: `group-002770-582094b660b8`
Grouped report: `Docs/researches/groups/group-002770-582094b660b8_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/wil_platform.h`
Purpose: public interface for optional platform-driver cooperation. It defines event, feature, and capability enums plus two callback tables: driver-to-platform ops and platform-to-driver reverse ops.

Important symbols/configuration:
- Enums:
  - `wil_platform_event`: firmware crash/reset/suspend lifecycle notifications.
  - `wil_platform_features`: currently external clock control and triple MSI.
  - `wil_platform_capa`: suspend-radio and clock/power capabilities.
- `struct wil_platform_ops`: platform services such as `bus_request`, `suspend`, `resume`, `notify`, capability query, and feature enablement.
- `struct wil_platform_rops`: reverse callbacks for `ramdump` and coordinated `fw_recovery`.
- Prototype `wil_platform_init` documents ownership/usage expectations for `ops`, `rops`, and `wil_handle`.

Dependencies/integration:
- Included by `wil6210.h`; platform hooks are stored inside `wil6210_priv` as `platform_ops` and `platform_handle`.
- Intended to decouple generic wireless driver logic from board/platform-specific power-management or recovery orchestration.

Risks:
- The API is pointer-heavy and loosely typed (`void *handle`, `void *wil_handle`), so lifetime and ownership must be managed carefully by both sides.
- Comments indicate platform copies `rops`; mismatched assumptions about persistence would be dangerous.

Study notes:
- Read this as an integration contract, not an implementation.
- For this subset, it mainly explains fields in `wil6210_priv` and why crash-dump / suspend code may notify external platform logic.
