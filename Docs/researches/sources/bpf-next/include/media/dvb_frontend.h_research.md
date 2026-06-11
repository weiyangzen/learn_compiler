# Research: sources/bpf-next/include/media/dvb_frontend.h

Source group: `group-003826-e345f79e0413`
Grouped report: `Docs/researches/groups/group-003826-e345f79e0413_research.md`

## `sources/bpf-next/include/media/dvb_frontend.h`
Purpose: major internal ABI for DVB frontend, tuner, analog demod, SEC, and tuning-property handling. Important symbols: `struct dvb_frontend_ops`, `struct dvb_tuner_ops`, `struct analog_demod_ops`, `struct dtv_frontend_properties`, `struct dvb_frontend`, tuning/search enums, and registration/suspend/resume helpers. Dependencies: broad kernel integration plus userspace DVB frontend ABI from `<linux/dvb/frontend.h>` and DVB core device registration. Risks/study notes: this header mixes legacy DVBv3 callbacks with DVBv5 property-cache flow, so reviewers need to distinguish deprecated paths from recommended `set_frontend`/`get_frontend`/stats behavior.
