# Research: sources/bpf-next/drivers/input/tests/input_test.c

Source group: `group-002031-1c533eed2a2e`
Grouped report: `Docs/researches/groups/group-002031-1c533eed2a2e_research.md`

## `sources/bpf-next/drivers/input/tests/input_test.c`
- Purpose: KUnit coverage for selected input-core helpers and invariants.
- Important symbols/config: suite `input_core`; fixture `input_test_init/exit` allocates and registers a virtual input device; tests cover polling (`input_setup_polling`, interval getters), timestamps, `input_match_device_id`, and exclusive grabs.
- Dependencies/integration: depends on KUnit plus public input-core APIs; uses `BUS_VIRTUAL` device IDs and two key capabilities as the test fixture.
- Risks/study notes: tests are API-surface checks, not driver/hardware simulation; `input_test_grab()` exercises both busy and success paths but does not populate a full handler lifecycle.
