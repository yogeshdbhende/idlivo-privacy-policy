# Idlivo Privacy Policy

**Effective date:** 31 December 2026  
**Product:** Idlivo – Smart Tab & Memory Manager  
**Contact:** yogeshdbhende@gmail.com

## 1. Overview

Idlivo is a Chrome extension that helps users manage inactive browser tabs using Chrome's native tab-discarding functionality and settings chosen by the user. An Idlivo account is not required.

Idlivo is designed to process the information required for tab management locally in the user's browser. This policy describes the information the extension accesses and stores in version 0.2.2.

## 2. Information the extension accesses

To provide its features, Idlivo accesses information made available by Chrome:

- **Tab URLs:** Read locally to identify website domains and apply the user's protected-website and priority-discard rules. The `tabs` permission may also make tab titles available to the extension, but the current tab-management logic does not use page titles.
- **Tab state:** Whether a tab is active, pinned, audible, loading or already discarded, so Idlivo can avoid discarding tabs that should be protected.
- **Tab identifiers and window identifiers:** Used locally to associate tab activity timestamps with tabs and windows.
- **User settings:** Whether automatic tab care is enabled, the selected inactivity period, and the user's website rules.

Idlivo does not read page contents, form entries, passwords or the text of websites.

## 3. Information stored locally

Idlivo uses Chrome's `chrome.storage.local` API to store:

- Automatic tab-care settings and the selected inactivity period.
- Protected-website and priority-discard domain rules.
- Local tab-activity timestamps and tab/window identifiers needed to determine inactivity.

This information is stored in the browser profile on the user's device. The current version does not intentionally save tab URLs, page titles or page contents as a browsing-history record.

## 4. How information is used

The information described above is used only to operate Idlivo's tab-management features: determine inactivity, apply website rules, check tab safety conditions, discard eligible tabs, and retain the user's settings.

## 5. Sharing, analytics and network transmission

The current Idlivo v0.2.2 source package contains no intentional analytics, advertising trackers, third-party analytics integrations or code that uploads tab information to an external server. The extension does not require an account or cloud storage to provide its tab-management features.

Idlivo does not sell users' browsing information. This statement describes the current extension package and may be revised if future versions add functionality or change data practices.


## Chrome Web Store Limited Use disclosure

Idlivo's use of information received through Chrome APIs is limited to providing the extension's disclosed tab-management purpose and related operational functions. This information is not used or transferred for advertising, sale, creditworthiness or unrelated purposes. Idlivo's handling of this information complies with the Chrome Web Store User Data Policy, including the Limited Use requirements.

## 6. Chrome permissions

- **Storage:** Saves settings, website rules and local tab-activity state.
- **Alarms:** Schedules periodic checks for automatic tab management.
- **Tabs:** Reads tab state and URLs locally to match website rules and check whether a tab can safely be discarded.

Idlivo does not request host permissions.

## 7. User choices and deletion

Users can turn automatic tab care on or off, change the inactivity period, and add or remove website rules in the extension. Users can remove Idlivo through Chrome's extension management page. Chrome manages removal of extension-local data when an extension is uninstalled.

## 8. Security

Idlivo is designed to minimise the information it accesses and keep the information needed for its features on the user's device. No software can guarantee absolute security. Users should keep Chrome and their operating system up to date.

## 9. Children's privacy

Idlivo is a general-purpose browser utility and is not designed to collect personal information from children. It does not provide an account or data-submission feature.

## 10. Changes to this policy

This policy may be updated if Idlivo's functionality, permissions or data practices change. The effective date at the top will be updated when a revised policy is published.

## 11. Contact

For questions about this policy or Idlivo's privacy practices, contact:

**Email:** [yogeshdbhende@gmail.com](mailto:yogeshdbhende@gmail.com)
