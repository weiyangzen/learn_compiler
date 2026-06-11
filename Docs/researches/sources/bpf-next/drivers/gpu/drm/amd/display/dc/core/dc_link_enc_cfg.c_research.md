# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/core/dc_link_enc_cfg.c

Source group: `group-001385-06a2601353a5`
Grouped report: `Docs/researches/groups/group-001385-06a2601353a5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/core/dc_link_enc_cfg.c`

- Purpose: manages assignment of DIG link encoder resources to streams/endpoints in `dc_state`, including flexible mappings for USB4/DPIA/mappable endpoints and transient-vs-steady assignment views during state transitions.
- Important symbols/configuration:
  - `link_enc_cfg_ctx` fields in `state->res_ctx`: `mode`, `link_enc_assignments[]`, `transient_assignments[]`, `link_enc_avail[]`.
  - `struct link_enc_assignment`: tracks `valid`, `ep_id`, `eng_id`, and retained `stream`.
  - `link_enc_cfg_link_encs_assign()`: core assignment algorithm with three phases:
    1. fixed physical endpoints first,
    2. retain previous assignments for flexible endpoints when still usable,
    3. allocate remaining flexible endpoints from available encoders or shared MST endpoint assignments.
  - `link_enc_cfg_validate()`: internal consistency checker for count, pointer matching, endpoint/encoder uniqueness, availability pool correctness, and `stream->link_enc` population.
  - `link_enc_cfg_set_transient_mode()`: flips current state to `LINK_ENC_CFG_TRANSIENT` when transient assignment count matches new-state stream count.
- Dependencies visible here:
  - Resource topology/capabilities from `dc->res_pool->res_cap->num_dig_link_enc` and `dc->res_pool->link_encoders[]`.
  - Link/stream metadata: `stream->link`, `link->connector_signal`, `link->eng_id`, `link->is_dig_mapping_flexible`, `link->ep_type`, `link->dpia_preferred_eng_id`.
  - Lifetime management via `dc_stream_retain()` / `dc_stream_release()`.
  - Logging/assertions via `DC_LOG_*` and `ASSERT`.
- Integration role:
  - This file is the policy engine behind choosing which encoder block drives which endpoint. It bridges resource allocation in `dc_state` with physical transmitter ownership and preserves assignments across commits when possible to minimize remapping churn.
  - It also provides query helpers used elsewhere to ask “which stream/link/encoder is currently paired?”
- Risks and sharp edges:
  - `clear_enc_assignments()` seeds `link_enc_avail[i] = (enum engine_id)i`; this assumes enum values line up with array indices exactly. The rest of the file also assumes `eng_id - ENGINE_ID_DIGA` is a safe index.
  - `link_enc_cfg_copy()` is a raw `memcpy()` of the whole config context, including retained stream pointers, with no visible refcount adjustment. That may be intentional for state cloning, but lifetime coupling is important.
  - `link_enc_cfg_set_transient_mode()` validates transient-mode entry only by comparing counts, not by checking endpoint/encoder identity or uniqueness.
  - `remove_link_enc_assignment()` searches `MAX_PIPES`, not `stream_count`; safe if unused slots are sanitized, but correctness depends on table hygiene.
  - Flexible-endpoint reuse in step (b) depends on stream pointer identity between states; if future code clones stream objects rather than reusing pointers, reuse behavior changes.
- Study notes:
  - The key mental model is “endpoint identity” (`display_endpoint_id`) versus “encoder identity” (`engine_id`). MST sharing is endpoint-based, not stream-based.
  - There are two views of assignments: steady committed mapping and transient mapping exposed while a new state is being staged.
  - Validation logic is worth reading closely because it documents the intended invariants more clearly than the assignment algorithm comments alone.
