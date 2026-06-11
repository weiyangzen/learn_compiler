# Research: sources/bpf-next/drivers/char/ipmi/ssif_bmc.c

Source group: `group-001086-67a273889ad8`
Grouped report: `Docs/researches/groups/group-001086-67a273889ad8_research.md`

## `sources/bpf-next/drivers/char/ipmi/ssif_bmc.c`
- Purpose: BMC-side SSIF implementation that exposes inbound host IPMI requests and outbound responses to userspace via a misc char device while acting as an I2C slave.
- Important symbols/config: `struct ssif_bmc_ctx` tracks I2C slave state, request/response buffers, response timeout, multipart progress, busy/aborting flags; state machine is `enum ssif_state`. Optional KUnit tests compile under `CONFIG_SSIF_IPMI_BMC_KUNIT_TEST`.
- Core logic: I2C slave callback `ssif_bmc_cb()` dispatches SMBus events to state handlers for start/read/write/stop. Write-side transactions assemble single- or multipart SSIF requests with optional PEC validation; read-side transactions emit single- or multipart responses, including PEC generation.
- User interface: misc device `ipmi-ssif-host`; `read()` blocks until a full request is available, `write()` submits a response, `poll()` signals pending requests, `open()` enforces single-user access.
- Timeout/integration role: `handle_request()` marks the BMC busy and arms a 500 ms timer; if userspace does not provide a response in time, `response_timeout()` clears busy and forces the protocol into an abort/retry path for the next valid start command.
- Risks/study notes: protocol handling is highly stateful and depends on correct busy/abort transitions. The KUnit suite covers several restart/abort/timeout edge cases, which is useful for understanding intended behavior.
