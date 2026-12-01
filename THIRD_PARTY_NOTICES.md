# Third-party notices

This repository contains, depends on or references third-party software and content. **The repository's AGPL-3.0-only license applies only to original first-party project material. It does not replace third-party terms, and no commercial agreement for this project automatically grants third-party rights.**

This is a good-faith audit summary, not a complete bill of materials or legal opinion. Exact versions are recorded in lockfiles or pinned requirements where available. Before distributing a binary, container, appliance or proprietary build, generate an SBOM from the actual release, include all required license texts and source offers, and have counsel review reciprocal or unclear terms.

| Component or group | License / action |
|---|---|
| Laravel framework and starter code | MIT; Laravel framework copyright Taylor Otwell. The AGPL license for ClientFlow does not replace Laravel's license. |
| PHP dependency tree | Primarily MIT, BSD-3-Clause and Apache-2.0. Exact versions and declared licenses are recorded in `composer.lock`. |
| dompdf/dompdf | LGPL-2.1-or-later. |
| dompdf/php-font-lib | LGPL-2.1-or-later. |
| dompdf/php-svg-lib | LGPL-3.0-or-later. |
| Nette components | Dual-choice BSD-3-Clause or GPL licenses as recorded in `composer.lock`; preserve their notices and select a compatible offered license. |
| lightningcss binary packages | MPL-2.0. The MPL file-level source and notice obligations apply if those files are distributed or modified. |
| Other JavaScript dependencies | MIT, ISC, Apache-2.0, BSD-3-Clause, 0BSD, BlueOak-1.0.0 and MIT-or-CC0-1.0, as recorded in `package-lock.json`. |
| Bunny Fonts integration | The Vite plugin can retrieve externally hosted fonts. Confirm the exact font family license and hosting/privacy terms before production deployment. |

## General obligations

- Keep copyright, attribution and license notices shipped with dependencies.
- Review package metadata and license files for the exact versions actually distributed; transitive dependencies can change.
- Source-available, copyleft, weak-copyleft, font, content and model licenses can impose obligations beyond simple attribution.
- Do not assume that an open-source software license grants trademark, patent, privacy, publicity, model, dataset or image rights.
- Dependencies downloaded by users or deployment tooling remain third-party material even when they are not committed to this repository.

Useful upstream references are listed for due diligence; upstream terms control:

- GNU AGPL: https://www.gnu.org/licenses/agpl-3.0.html
- SPDX license identifiers: https://spdx.org/licenses/
- PyMuPDF licensing (where applicable): https://pymupdf.io/licensing
- Unsplash License (where applicable): https://unsplash.com/license

Last audited: 2026-12-01. Re-audit before each commercial release.
