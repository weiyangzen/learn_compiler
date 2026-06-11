# Research: sources/bcc/examples/networking/vlan_filter/data-plane-tracing.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/vlan_filter/data-plane-tracing.py`
- Purpose: user-space parser/exporter for VXLAN packets, printing or Kafka-sending host/VNI/VLAN/inner-flow metadata.
- Key symbols/config: manual argv parsing for interface/Kafka target; raw offsets decode outer IPs, UDP ports, VNI, inner MACs, VLAN ID, inner IPs/ports; if `-k` is set it publishes CSV-like records to Kafka.
- Integration/risk/study notes: very offset-dependent and fragile; several field extractions look suspect (`VNI` and `VLANID` add bytes instead of assembling bitfields, `src_vm_port` duplicates byte 88), so this is best studied as an example of packet scraping, not trusted decoding.
