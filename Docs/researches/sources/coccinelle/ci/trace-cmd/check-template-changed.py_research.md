# Research: sources/coccinelle/ci/trace-cmd/check-template-changed.py

## Purpose
This script decides whether the trace-cmd CI pipeline must rebuild its CloudStack VM template. It hashes `prepare-template.sh`, queries CloudStack for an existing `coccinelle-trace-cmd` template tagged with that hash, and prints a child-pipeline YAML fragment with variables that control downstream jobs.

## Important APIs/Data Structures
- `hashlib.file_digest(..., "sha512").hexdigest()`: computes a content hash for the template preparation script.
- `cs.CloudStack(...)`: API client configured from `CLOUDSTACK_API_KEY` and `CLOUDSTACK_SECRET_KEY`.
- `is_template_up_to_date(cloudstack, template_script_hash)`:
  - lists self-owned templates named `coccinelle-trace-cmd`
  - extracts the tag with key `hash`
  - compares it to the local script hash
- Environment variables used:
  - `CLOUDSTACK_API_KEY`
  - `CLOUDSTACK_SECRET_KEY`
  - `CI_PIPELINE_ID`
- Printed YAML variables:
  - `template_script_hash`
  - `rebuild_template`
  - `CI_PARENT_PIPELINE_ID`
  - `.runner-tags`

## Control Flow
1. Open `prepare-template.sh` in binary mode and compute its SHA-512 digest.
2. Construct a CloudStack client from CI secrets.
3. Query for self templates named `coccinelle-trace-cmd`.
4. If no template or hash tag is found, mark the template stale.
5. Negate the result into `rebuild_template`.
6. Read `CI_PIPELINE_ID` and print a YAML document that includes the shared child pipeline definition and injects the computed variables.

## Dependencies
- Python standard library: `hashlib`, `os`.
- Third-party `cs` CloudStack client.
- CloudStack endpoint `https://sesi-cloud-ctl1.inria.fr/client/api/`.
- Local `prepare-template.sh` content as the invalidation source of truth.

## Integration Points
- Feeds GitLab CI child-pipeline generation by printing YAML to stdout.
- Couples template freshness to the exact bootstrap script content, which is a sensible integration contract for immutable template rebuilds.
- Downstream `pipeline.yml` consumes `rebuild_template` and runner tag variables.

## Risks
- Uses only `prepare-template.sh` for freshness detection; changes elsewhere in the template provisioning logic would not trigger rebuilds unless reflected in that script.
- Assumes the first returned template is the relevant one.
- Missing environment variables or CloudStack API failures will crash the script rather than emit a safe fallback.
- The emitted YAML relies on Python boolean stringification (`True`/`False`) matching downstream shell comparisons.

## Test/Build Signals
- Successful output generation is a CI orchestration signal rather than a product test.
- Template rebuilds are expected only when bootstrap content changes, which reduces unnecessary CI cost.
