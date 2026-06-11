# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_ddc_types.h

Source group: `group-001387-0a0babbd6141`
Grouped report: `Docs/researches/groups/group-001387-0a0babbd6141_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_ddc_types.h`
Purpose: shared type definitions for DDC, I2C-over-AUX, and raw AUX transactions.

Important symbols/configuration:
- Transaction enums:
  - `enum aux_transaction_type`, `enum i2caux_transaction_action`, `enum aux_transaction_reply`.
  - `enum ddc_transaction_type` classifies how DDC service currently talks to the sink.
  - `enum i2c_command_engine` with default `DDC_I2C_COMMAND_ENGINE` set to software.
- Payload structs:
  - `aux_request_transaction_data` / `aux_reply_transaction_data` are low-level request/reply carriers.
  - `aux_payload` is the higher-level command used broadly in DC link code: flags for I2C-over-AUX vs DPCD, read/write, MOT, status update, defer delay, reply byte.
  - `i2c_payload` and `i2c_command` package multi-payload I2C transactions.
- Physical/service objects:
  - `struct ddc` holds GPIO pin objects and hardware DDC channel metadata.
  - `struct ddc_service` adds link/context, transaction mode, dongle type, EDID cache buffer (`2048` bytes).

Dependencies:
- Uses `struct gpio`, `struct dc_context`, `struct dc_link` from other DC headers.

Integration role:
- Type foundation for link detection, EDID reading, AUX transfers, dongle classification, and DMUB async AUX helpers declared in `dc.h`.
- `dc_link` stores a `struct ddc_service *ddc`, so this is a core transport layer.

Risks:
- `DEFAULT_AUX_MAX_DATA_SIZE` is only `16`; callers must chunk larger transfers correctly.
- `ddc_service` embeds a fixed EDID cache buffer and mutable transaction flags; concurrency assumptions are not encoded.
- The default to software I2C engine may affect timing/performance unless explicitly overridden.

Study notes:
- Distinguish the layers: raw AUX request/reply structs, generic `aux_payload`, then `ddc_service` as the persistent per-link transport/cache object.
- `display_dongle_type` is important for downstream policy decisions elsewhere.
