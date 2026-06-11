# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/dynack.c

Source group: `group-002760-48fa040f2bcd`
Grouped report: `Docs/researches/groups/group-002760-48fa040f2bcd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/dynack.c`
Implements dynamic ACK timeout estimation by correlating transmitted frame timestamps/durations with observed ACK timestamps and then programming slot/ACK/CTS timeouts. Key symbols are `ath_dynack_sample_tx_ts`, `ath_dynack_sample_ack_ts`, `ath_dynack_compute_to`, `ath_dynack_compute_ackto`, `ath_dynack_reset`, and `ath_dynack_init`; constants like `COMPUTE_TO`, `LATEACK_DELAY`, and the EWMA parameters govern convergence. It depends on TX/RX timestamp metadata, station lookup, BSSID mask filtering, per-node `ackto`, and hardware timeout setters; integration-wise it is a feedback loop that adapts timing for long-distance or unusual channel-width links. Risks are timestamp correlation ambiguity, ring-buffer wrap/drop behavior, late-ACK fallback heuristics during auth/assoc exchanges, and the assumption that ACK samples can be reliably matched by temporal ordering alone.
