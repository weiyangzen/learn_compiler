# Research: sources/bpf-next/drivers/tty/ipwireless/network.h

Source group: `group-003374-441932b2f89c`
Grouped report: `Docs/researches/groups/group-003374-441932b2f89c_research.md`

## `sources/bpf-next/drivers/tty/ipwireless/network.h`
- Purpose: public interface for the IPWireless network/PPP layer.
- Important symbols/configuration: channel IDs `IPW_CHANNEL_RAS`, `IPW_CHANNEL_DIALLER`, `IPW_CHANNEL_CONSOLE`, and `NO_OF_IPW_CHANNELS`. Public APIs cover hardware event ingress, TTY association, PPP open/close, and PPP channel metadata queries.
- Dependencies: only basic types plus forward declarations for `ipw_network`, `ipw_tty`, and `ipw_hardware`.
- Integration role: this header defines the contract used by the hardware layer to push control/data upward and by the TTY layer to trigger PPP state transitions.
- Risks: channel numbering is ABI-like within this driver family; mismatches with hardware protocol or TTY assumptions would misroute data.
- Study notes: use this header as the minimal map of which services the network layer exposes to the rest of the driver.
