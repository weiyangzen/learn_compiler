# Research: sources/gcc/gcc/diagnostics/metadata.h

## Purpose
`metadata.h` defines the optional metadata bundle that can be attached to a diagnostic. It carries structured information such as CWE identifiers, violated rules, lazily created digraphs, and custom SARIF property extensions.

## Important APIs/Data Structures
- `diagnostics::metadata` stores `m_cwe`, a vector of borrowed `rule*`, and an optional `lazy_digraphs` pointer.
- `metadata::rule` is an abstract base class for rule references with `make_description` and `make_url`.
- `metadata::precanned_rule` is a simple concrete rule implementation backed by constant strings.
- `lazy_digraphs` is a `lazily_created<std::vector<std::unique_ptr<digraphs::digraph>>>`, allowing sinks to realize graph payloads only if needed.
- `maybe_add_sarif_properties` is a virtual extension hook for SARIF result-object enrichment.
- `get_cwe_url(int)` is declared as a helper for turning a CWE number into a link target.

## Control Flow
Diagnostics code constructs or subclasses `metadata`, optionally adds a CWE ID and one or more borrowed rules, and may associate a lazily created graph container. Sinks later query the object: HTML and SARIF consumers render rule/CWE labels and realize digraphs only if present. The default `maybe_add_sarif_properties` is a no-op, but subclasses can override it to attach custom SARIF properties during serialization.

## Dependencies
The header depends on `lazily-created.h`, `auto_vec`, `label/allocation` helpers available in GCC headers, and forward declarations for SARIF objects and directed graphs.

## Integration Points
`diagnostic_info` can point at a `metadata` object; HTML sink code reads CWE/rule data and optional graphs, while SARIF output can use both the standard fields and `maybe_add_sarif_properties`. The lazy digraph field also integrates with graph-reporting features in advanced diagnostics.

## Risks
- Rules are stored as borrowed pointers, so their lifetime must exceed metadata use.
- Lazy digraph realization hides potentially expensive graph construction behind sink consumption.
- The API mixes raw allocation-returning virtuals (`make_description`, `make_url`) with RAII wrappers at call sites, so ownership discipline matters.

## Test/Build Signals
HTML selftests in `html-sink.cc` exercise metadata rendering for CWE and rules. Build compatibility also depends on SARIF and digraph classes continuing to satisfy the forward-declared interfaces used here.
